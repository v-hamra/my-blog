---
title: "Custom Roles in GitHub Enterprise: Three Levels and One Common Trap"
date: 2026-06-15
draft: false
tags: ["github-enterprise", "governance", "custom-roles", "platform-engineering"]
summary: "There are three different kinds of custom roles in GitHub Enterprise, and they have very different scopes. Pick the wrong one and you either over-grant access or sentence someone to manual assignment across hundreds of repos."
ShowToc: true
TocOpen: true
---

A few weeks ago I was sitting in on a customer call where a colleague made a recommendation that initially sounded reasonable but kept nagging at me afterwards. The customer wanted a small group of security engineers to be able to manage code scanning results and webhooks across a handful of repositories. My colleague's advice: *"create the team in each repository where you need this role to apply, because the custom role with repo-level permissions only works at assignment at that level."*

The advice wasn't wrong — but it was answering a different question than the one I would have asked. The reason the recommendation stuck in my head is that there are actually **three different kinds of custom roles** in GitHub Enterprise, and they have very different scopes. Pick the wrong one and you either over-grant access to the entire organization, or you sentence someone to assigning the role manually across hundreds of repositories every time the team grows. Pick the right one and a single assignment covers exactly what you need.

This post is the explainer I wish someone had given me when I first encountered this.

---

## The three levels at a glance

GitHub Enterprise lets you define custom roles at three different scopes:

| Level | Scope of the permissions | Where the role lives | Who can create it |
|---|---|---|---|
| **Custom enterprise role** | Enterprise-level settings (audit log, creating orgs, billing-adjacent) | Enterprise account | Enterprise owners |
| **Custom organization role** | Org settings + (optionally) **all current and future repositories** in that org | Organization | Org owners (or members with the right base permission) |
| **Custom repository role** | A **specific repository's** actions only — issues, PRs, secrets, code scanning, webhooks, etc. | Organization (defined once, assigned per repo) | Org owners |

The trap is that all three are configured under "custom roles" in the UI, and all three work by inheriting a base role and adding extra permissions on top. The user experience makes them feel similar. But the **scope of where the role applies** is fundamentally different in each case, and that difference is where governance decisions live.

---

## Custom organization roles — broader than they look

When I started looking at custom organization roles I assumed they were limited to organization settings — things like "view audit log" or "manage billing." That's how they were originally introduced. But GitHub has since expanded them to **also include repository permissions**, applied across the entire org.

From the GitHub Docs on custom organization roles:

> "You can also create a custom organization role that includes permissions for repositories. **Repository permissions grant access to all current and future repositories in the organization.**"
> — [About custom organization roles](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-peoples-access-to-your-organization-with-roles/about-custom-organization-roles)

The combination works like this: you pick a base repository role (Read, Triage, Write, Maintain, Admin) and you can layer additional permissions on top. The role is then assignable to a team or a user **once**, and it covers every repository in the organization, including ones that don't exist yet.

This is a big deal for governance. If your security team needs to manage code scanning results across the entire org, a custom **organization** role that combines `Triage` (base) + `delete code scanning results` (additional) gets the job done with one role and one team assignment. Add a new repo tomorrow — the role applies automatically.

The "additional repository permissions on a custom organization role" capability is currently labeled public preview in the GitHub Docs, so worth verifying it's still where you expect it to be when you read this. The docs themselves note: *"Adding repository permissions to a custom organization role is currently in public preview and subject to change."*

---

## Custom repository roles — surgical, per-repo

Custom repository roles are different. They're defined at the org level (so the role definition is reusable), but they only apply to **specific repositories you assign them to**. From the docs:

> "Custom organization roles differ from repository roles by granting permissions across **all** current and future repositories in the organization. Custom repository roles, however, allow you to grant permissions to **specific** repositories within the organization."
> — [About custom repository roles](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/about-custom-repository-roles)

The mechanic: you create the role once, then for each repository where it should apply, you assign it to an individual or a team **at the repository's settings level**. This is the part that triggered my colleague's recommendation. If you want the role on five repos, you assign it five times. If you want it on a thousand repos and you don't already have a team that has access to all of them, you have a real operational problem.

Custom repository roles are the right tool when:

- The permission set should apply to **a known, bounded subset** of repositories, not the whole org.
- Different repos need **different** permission combinations (e.g., contractors with limited write on repo A, full triage on repo B).
- You need to delegate the assignment decision to **repository admins** rather than centralizing it at the org level.

They're the wrong tool when you actually want "everywhere in the org" — that's what custom organization roles are for, and it's the exact mistake that leads to the "create the team in each repo" workaround.

---

## Custom enterprise roles — the new top-level

Custom enterprise roles are a more recent addition (still labeled in preview at the time of writing) and they exist at the enterprise account scope. Their permission set is explicitly **not** about repositories — it's about the enterprise-level operations that normally only an enterprise owner can perform. Things like viewing the enterprise audit log, creating new organizations, or managing certain billing-adjacent settings. From the GitHub Docs:

> "Custom enterprise roles allow you to create roles for enterprise-level operations, helping you delegate enterprise administrative tasks without granting full enterprise ownership."
> — [Roles in an enterprise](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/enterprise-fundamentals/roles-in-an-enterprise)

There's also a related (and easy to confuse) feature called **enterprise-defined custom organization roles**, which became generally available in February 2026. These are organization roles whose definition is centralized at the enterprise level, then made available to every org for assignment. Org admins can assign them but cannot edit them. Useful for enforcing a consistent role shape across many orgs in a regulated environment — for example, a "Security Auditor" role with the same permissions in every subsidiary of a holding company.

> "Enterprise-defined custom organization roles are now generally available. Enterprise admins can create custom organization roles that are then available to all organizations in the enterprise for assignment."
> — [GitHub Changelog, February 2026](https://github.blog/changelog/2026-02-23-enterprise-defined-custom-organization-roles-are-generally-available/)

The distinction matters: an enterprise-defined custom org role is still an **organization** role for purposes of permissions — it just happens to be defined upstream. A custom enterprise role is a fundamentally different beast — it grants enterprise-scope permissions, not repo or org permissions.

---

## The decision matrix

When a customer or a colleague asks "I need to give X group of people Y level of access to Z scope of repositories," I run through this in my head:

1. **Does the permission set apply to all repositories in the org, including future ones?** → Custom organization role with base repo role + additional permissions. One role definition, one team assignment, automatic coverage of new repos.
2. **Does the permission set apply to a specific subset of repositories**, with a need to keep that subset bounded and explicit? → Custom repository role, assigned per repo. Yes, there is per-repo assignment overhead — that's the point of using this scope instead of an org role.
3. **Is the same role definition needed across many orgs in the enterprise**, with consistent permissions everywhere? → Push the org role definition up via enterprise-defined custom organization roles, so each org inherits the same role shape and org admins can only assign, not edit.

Custom enterprise roles don't appear in this matrix because they're not about repository access — they're for delegating enterprise-level operations like viewing the enterprise audit log or creating new organizations. If the question on the table is "who gets to do what in our repositories," custom enterprise roles are the wrong tool entirely. Worth mentioning here only because the UI proximity in the "custom roles" surface area makes them easy to reach for by mistake.

The "create the team per repo" pattern is a symptom of having reached for a custom **repository** role when the situation actually called for a custom **organization** role. The hint is whether the customer would object to "every current and future repo in the org gets this." If they wouldn't object — org role. If they would — repo role, and the per-repo assignment overhead is a feature, not a bug.

---

## What I'd push back on if I heard the recommendation again

Three questions I'd raise before accepting "we'll create the team in each repo":

1. **Does the permission set actually need to be limited to specific repos?** If the answer is "no, security engineers need this everywhere," a custom organization role with the right base + additional permissions is one role + one team assignment instead of N team assignments per repo.
2. **What happens when a new repo is created?** With a custom org role: it's automatically covered. With a custom repository role: someone has to remember to assign the team in the new repo, every time. That's the kind of governance debt that compounds.
3. **Is there an enterprise-level standardization need?** If yes, push the role definition up to the enterprise via enterprise-defined custom organization roles, so that other orgs in the enterprise inherit the same role shape.

The deeper lesson, for me, has been that "custom roles" in GitHub looks like one feature in the UI but is really a family of related features at three different scopes. Knowing which scope solves which problem is the actual governance work. The UI similarity hides the architectural difference, and the architectural difference is the entire point.

---

## Sources

- [About custom organization roles](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-peoples-access-to-your-organization-with-roles/about-custom-organization-roles) — GitHub Docs
- [About custom repository roles](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/about-custom-repository-roles) — GitHub Docs
- [Roles in an enterprise](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/enterprise-fundamentals/roles-in-an-enterprise) — GitHub Docs
- [Creating custom roles in an enterprise](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-accounts-and-repositories/managing-roles-in-your-enterprise/create-custom-roles) — GitHub Docs
- [Enterprise-defined custom organization roles are generally available](https://github.blog/changelog/2026-02-23-enterprise-defined-custom-organization-roles-are-generally-available/) — GitHub Changelog, Feb 2026
- [Enterprises can create organization roles for use across their enterprise (preview)](https://github.blog/changelog/2025-08-21-enterprises-can-create-organization-roles-for-use-across-their-enterprise-and-custom-role-limits-have-been-increased/) — GitHub Changelog, Aug 2025
