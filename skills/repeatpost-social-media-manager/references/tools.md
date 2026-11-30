# Tools reference

All 35 RepeatPost tools, grouped by area. The server gives you each tool's full description and input schema; this file adds when to use each tool, its key inputs, whether it reads or changes data, the OAuth scope it needs, and whether to ask the user first ([section 9 of SKILL.md](../SKILL.md#9-safety-permissions-and-confirmation)).

- **Effect:** "Read" changes nothing. "Change" creates, edits, publishes or deletes something.
- **Channel ids:** `integrationId` (number) is only for creating posts. Every `channelId`, and `accountUuid` in `listPosts`, is the channel's uuid `id` from `integrationList`.
- **Scopes:** `mcp:read`, `mcp:write`, `mcp:publish`, `mcp:delete` and `mcp:ai`, as approved at sign-in. The workspace role is always the ceiling: a Viewer can only read, whatever scopes were approved.

## Workspaces and account

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `listWorkspaces` | Read | Workspaces the user can access, with each one's role and whether it's active (`isCurrent`). Use when the user names a workspace or the channels don't match | None | `mcp:read` | No |
| `switchWorkspace` | Change | Switches the active workspace for the rest of the session: posts, media, channels and billing then refer to it | `workspaceUuid` (exact, preferred) or `name` (refused if two workspaces share it) | `mcp:read` | Yes |
| `creditsBalance` | Read | AI credit balance (free and paid) and the cost of each AI action. Use before generating several captions, or when one fails | None | `mcp:read` | No |

## Channels and platform rules

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `integrationList` | Read | Connected channels with platform, name, status, character limit, remaining posting capacity and both ids. Call it first in any posting task | `page`, `limit` (1-100) | `mcp:read` | No |
| `integrationSchema` | Read | A platform's character limits, supported media and per-post settings schema. Call it before writing for a platform | `platform`, as in the channel's `platform` field | `mcp:read` | No |

## Platform-specific helpers

Each takes the channel's uuid `id` as `channelId`. Put the returned id in the post's settings, in the field the settings schema names. See [platforms.md](platforms.md).

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `listPinterestBoards` | Read | A Pinterest account's boards. A Pinterest post needs a board id | `channelId` | `mcp:read` | No |
| `createPinterestBoard` | Change | Creates a board on the user's real Pinterest account, public unless `privacy` is SECRET | `channelId`, `name`; optional `description`, `privacy` (PUBLIC or SECRET) | `mcp:write` | Yes |
| `listSlackChannels` | Read | A Slack workspace's channels. A Slack post needs the channel to post in | `channelId` | `mcp:read` | No |
| `listDiscordChannels` | Read | A Discord server's channels. A Discord post needs the channel to post in | `channelId` | `mcp:read` | No |
| `listWordPressPostTypes` | Read | A WordPress site's post types, such as post and page | `channelId` | `mcp:read` | No |
| `listWordPressCategories` | Read | A WordPress site's categories, with ids | `channelId` | `mcp:read` | No |
| `listWordPressTags` | Read | A WordPress site's tags, with ids | `channelId` | `mcp:read` | No |

## Posts

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `schedulePost` | Change | Creates a draft, or a post scheduled for a future time, on one channel, or on 2 or more as one post group. Never publishes immediately. A scheduled post can come back as PENDING_APPROVAL instead of SCHEDULED. Images are fitted to each channel and changes are listed in `mediaFitted`. An identical repeated request returns the existing post | `content`, `type` (draft or schedule); `integrationId` or `integrationIds`; `scheduledFor` (future ISO 8601 UTC) to schedule; optional `mediaUrls`, `settings` or `settingsByIntegration`, `requiresApproval` with `approverIds`, `clientRef` | `mcp:write` for drafts, `mcp:publish` to schedule | Yes, to schedule. Drafts don't need it |
| `listPosts` | Read | Posts across all channels, filtered by status, channel, group and dates. Text is cut to 280 characters | `status`, `accountUuid`, `postGroupUuid`, `startDate`, `endDate`, `page`, `limit` (1-100) | `mcp:read` | No |
| `getPost` | Read | One post in full: content, channel, platform, schedule time, status and any `postGroupUuid`. Use it before showing, editing or deleting a post | `postUuid` | `mcp:read` | No |
| `updatePost` | Change | Edits one channel's draft or scheduled post; only the fields sent change. `type` draft unschedules, schedule (re)schedules at `scheduledFor`, and now publishes immediately, which can't be undone (on a channel that requires approval, the post goes to PENDING_APPROVAL instead). Published and publishing posts can't be edited | `postUuid`; optional `content`, `type`, `scheduledFor`, `mediaUrls`, `tags` (workspace tag ids; [] clears them) | `mcp:write`, or `mcp:publish` to schedule or publish | Yes |
| `deletePost` | Change | Deletes one channel's post from RepeatPost; it stays live on the platform. With `deleteOnPlatform` true, the real post and its engagement are deleted too, which can't be undone. That part is Owner-only: for an Admin, only the RepeatPost copy is deleted and `remote.outcome` says the platform part was skipped | `postUuid`; `deleteOnPlatform` (default false) | `mcp:delete` | Yes |

## Post groups

A post group is one post created for several channels at once. Each post in it carries the same `postGroupUuid`.

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `getPostGroup` | Read | Each channel's post in a group, with status, schedule time and whether it can still be edited (`readOnlyReason`) | `postGroupUuid` | `mcp:read` | No |
| `publishPostGroup` | Change | Publishes a group's scheduled and failed posts now on every channel, which can't be undone. With `includeDrafts` true the group's drafts are eligible as well; that adds drafts, it doesn't limit publishing to them. Skips posts waiting for approval, already published, or on channels the user can't publish to, each with a reason. A result means publishing has started; each channel's outcome follows, so confirm PUBLISHED later with `getPostGroup` or `getPost` | `postGroupUuid`; `includeDrafts` (default false) | `mcp:publish` | Yes, after `getPostGroup` and a preview of every post that could be published |
| `retryPostGroup` | Change | Puts a group's failed posts back in the queue; nothing is published at that moment. A post keeps its own time if it's still ahead; otherwise it goes at `scheduledFor`, or two hours from now without one | `postGroupUuid`; `scheduledFor` (future ISO 8601 UTC) | `mcp:publish` | Yes, and show when each post will go |
| `deletePostGroup` | Change | Deletes a group's unpublished posts (drafts, scheduled, failed and waiting for approval) from RepeatPost. Published posts, and posts on view-only channels, are kept; nothing is deleted on the platforms. The result lists each post as deleted or kept, with the reason | `postGroupUuid` | `mcp:delete` | Yes, after `getPostGroup` and a preview of every post that would be deleted |

## Captions and brand voice

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `generateCaption` | Change | Writes one ready-to-publish caption (text only) in the brand voice that applies, using 1 AI credit. Returns the caption, the new credit balance and the voice applied. Saves and posts nothing | `prompt`; optional `platform`, `includeHashtags` (adds 2-4), `tone`, `brandVoice` or `channelId` | `mcp:ai` | Mention the credit cost before generating several |
| `listBrandVoices` | Read | The workspace's brand voices, with uuid, name, description, status and which is the default | None | `mcp:read` | No |
| `getBrandVoice` | Read | Which voice applies to the workspace or a channel, and why (pinned to the channel, from a channel group, or the workspace default), with its colours, logo URLs and visual style | `channelId` or `voiceName` | `mcp:read` | No |
| `setDefaultBrandVoice` | Change | Makes a voice the workspace default for future captions and branded images, except where a channel or channel group has its own | `voiceName` | `mcp:write` | Yes |

## Media library

File entries carry a public `url`, which you attach to posts with `mediaUrls`, and a storage `path`, which `mediaDelete` needs.

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `mediaList` | Read | Searches files in every folder by name, type and favourite status | `q`, `type`, `favorite`, `page`; `offset`, which the schema describes as files per page (1-100), not a starting position | `mcp:read` | No |
| `mediaBrowse` | Read | Lists the folders and files directly inside one folder, or the root when `folderId` is omitted | `folderId`, `q` (name or caption), `type` (all, image, video or document), `favorite` (all, favorite or unfavorite), `page`, `offset` (files per page, 1-100, as in `mediaList`) | `mcp:read` | No |
| `mediaUpload` | Change | Adds a file from a public URL (images, GIFs and short videos up to 100 MB) or from base64 data (small files). Returns its id, `url` and `path` | `url`, or `base64` with `mimeType` and `fileName`; optional `folderId`, `name`, `caption` | `mcp:write` | No |
| `folderCreate` | Change | Creates a folder. Fails if one with the same name already exists there | `name`; optional `parentId` (root when omitted) | `mcp:write` | No |
| `mediaMove` | Change | Moves files and folders into another folder. A folder can't be moved into itself | `entities` (each an `id` and `entity`: file or folder), `targetFolderId` (null for the root) | `mcp:write` | No. If you chose the items, list them first |
| `mediaFavorite` | Change | Toggles the favourite flag: favourites become unfavourited, and the others become favourites | `entities` | `mcp:write` | No. Check each item's current flag first |
| `mediaRename` | Change | Renames a file or folder, or changes a file's caption (null clears it) | `entity`, `id`; `name`, `caption` | `mcp:write` | Yes |
| `mediaDelete` | Change | Deletes files and folders. Deleting a folder deletes everything inside it | `entities`, with each file's `path` | `mcp:delete` | Yes |

## Graphics

Neither tool uses an AI model or AI credits. Read [graphics.md](graphics.md) before using them.

| Tool | Effect | Purpose and when to use | Key inputs | Scope | Ask first |
|---|---|---|---|---|---|
| `renderGraphic` | Change | Renders an SVG you design to an opaque PNG and saves it as a new file in the media library | `svg` (up to 200 KB); `size` or `width` with `height`; optional `fileName`, `folderId`, `caption` | `mcp:write` | No |
| `brandImage` | Change | Adds the brand logo, and optionally a frame or caption band, to a library image and saves a new file. The original is unchanged | `mediaId` or `mediaUrl`; optional `brandVoice` or `channelId`, `logoPosition`, `logoScale`, `frame`, `captionStrip`, `fileName`, `folderId` | `mcp:write` | No |

## Not available through MCP

There are no tools for analytics or engagement data, comments and messages, connecting channels, accounts and billing, AI images or videos, listing workspace users (needed for `approverIds`) or listing workspace tags (needed for `tags`). Use `approverIds` and `tags` only with ids the user gives you or a tool returned.
