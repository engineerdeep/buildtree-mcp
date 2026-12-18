---
name: share-build
description: Share a mobile build with testers through buildtree. Use when someone wants to send, share, distribute, install or test an Android or iOS build, wants the install link or QR code for a build, or asks for the latest build of an environment or branch.
---

# Share a build with testers

Find the build the user means and hand back links they can forward. If the build does not exist yet, offer to make and upload it.

## Find the build

1. Get the project slug from `buildtree_list_projects`. Use the only project, or ask which one when there are several.
2. Call `buildtree_list_builds` for that project, newest first. Only share builds whose status is `ready`.
   - "latest", "current" or "the build on dev" means the environment's checkpoint: filter by the environment and set branch to `checkpoint`.
   - A feature or branch name means a pre-merge build: filter by that branch.
   - A version number: match it in the list.
3. Call `buildtree_get_install_links` with the build id you picked.

**Android or iOS:** the build list does not name the platform. When the user asks for one platform and you cannot tell which build that is, do not guess. Give the folder link, because it offers each platform's newest build, and say why. If they need a pinned link, ask which version they mean.

## Hand it over

- Give the **pinned link** (always this exact build) and the **folder link** (always the newest build for that environment or branch). Say which is which.
- Offer a short message for testers: app name, version and link.
- For iOS, add that an ad hoc build installs only on iPhones already registered on the project's Devices page.

## When there is no build yet

Say what is missing and name the closest build in the list. If the user wants a new one, confirm the build command and the environment with them first, then use `buildtree_build` and `buildtree_upload`. The upload returns the same links. If the app has no buildtree config yet, start with `buildtree_detect_project`.

## Rules

- Do not build, upload or create a project unless the user asked for it.
- Only pass on links the tools returned.

## Example

User: "Send the QA team the latest build on staging."

1. `buildtree_list_builds` for `trail-atlas`, environment staging, branch `checkpoint`. The first ready row is v2.4.0 (118).
2. `buildtree_get_install_links` with that row's id.
3. Reply: "Trail Atlas v2.4.0 (118) on staging. This exact build: <pinned link>. Always the newest on staging: <folder link>. Message for the team: ..."
