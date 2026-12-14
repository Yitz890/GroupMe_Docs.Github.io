# GroupMe Android 16.42.3 — API endpoint map

Source: `GroupMe_16.42.3_APKPure.apk`. I decompiled `classes3.dex`, `classes4.dex` and
`classes5.dex` with jadx 1.4.7. The decompiled code is in `jadx_out3/`, `jadx_out4/`,
`jadx_out5/`. The raw class → method → path dump is in `endpoints.tsv`.

## Base URLs

`com.groupme.android.Configuration` builds every GroupMe API URL:

| Name | Code | Production value |
|---|---|---|
| v1 host | `"api." + host + "/v1"` | `https://api.groupme.com/v1` |
| v2 host | `"v2." + host` | `https://v2.groupme.com` |
| v3 host | `"api." + host + "/v3"` | `https://api.groupme.com/v3` |
| v4 host | `"api." + host + "/v4"` | `https://api.groupme.com/v4` |

`host` is `groupme.com` in production (`groupme-b.com` in the staging build).
All URLs are `https://` + version host + path.

Files: `https://file.groupme.com/v1/...` (`"file."` + host + `"/v1"`),
uploads: `https://m.groupme.com/uploads`, images: `i.groupme.com`,
media search proxy: `https://media-proxy.groupme.com/json.aspx`.
Push socket: `wss://push.groupme.com:443/faye`.

## Auth and common headers

- `X-Access-Token: <token>` — see `LoginRequest`, `EmailVerificationRequest`.
  (`LoginRequest` uses the hashed login token for the password login call.)
- `Content-Type: application/json` — `BaseRequest.getBodyContentType()`.
- Optional: `X-Client-Capabilities`, `X-Scenario-Id`, `Request` (diagnostic name).
- HTTP method map used in the classes: `0` = GET, `1` = POST, `2` = PUT, `3` = DELETE
  (`BaseRequest.logNetworkMetrics`).

## Correction: not all calls use `/v3`

The app uses four API hosts. A large part of the traffic is **not** on `/v3`.
Host getters are in `Configuration`: `getVersion1Host()` = `api.groupme.com/v1`,
`getVersion2Host()` = `v2.groupme.com` (no version path), `getVersion3Host()` =
`api.groupme.com/v3`, `getVersion4Host()` = `api.groupme.com/v4`.
You can check any class with `python tools/host_map.py`.

Calls on `https://v2.groupme.com` (`getVersion2Host`):

| Method | Path | Class |
|---|---|---|
| POST | `/access_tokens` | `LoginRequest`, `MfaLoginRequest` |
| POST | `/access_tokens/current/destroy` | `InvalidateSessionRequest` |
| GET | `/users/{user_id}` | `UserInfoRequest` |
| POST | `/read_receipts` | `ReadReceiptRequest` |
| POST | `/groups/{id}/clear_history` | `ClearHistoryRequest` |
| POST | `/direct_messages/clear_history?other_user_id={id}` | `ClearHistoryRequest` |
| POST | `/groups/{id}/memberships/mute` or `/unmute` | `MuteGroupRequest` |
| POST | `/groups/{id}/memberships/destroy` | `LeaveGroupRequest` |
| POST | `/groups/{id}/memberships/activate` | `RejoinGroupRequest` |
| POST | `/groups/{id}/memberships/{member_id}/destroy?force=true` | `BanMemberRequest` |
| POST | `/groups/{id}/memberships/{member_id}/activate` | `UnbanMemberRequest` |
| POST | `/invites/{token}/claim` | `ClaimInviteRequest` |
| POST | `/phone_number_changes`, `/phone_number_changes/{id}/confirm` | `ChangePhoneNumberRequest`, `VerifyPhoneNumberRequest` |
| POST | `/push_registrations/destroy` | `UnregisterGroupmePushRequest` |
| POST | registration flow (`/registrations/...`, `/email_password_resets`, `/registrations/change_number`, `/registrations/facebook_create`, `/registrations/google_plus`) | `welcome/*` classes |

Calls on `https://api.groupme.com/v1` (`getVersion1Host`):

| Method | Path | Class |
|---|---|---|
| POST | `/conversations/{id}/call/token/refresh`, `/call/heartbeat`, `/call/disconnect` | calling requests |
| POST | `/call/disconnect` | `DMCallDisconnectRequest` |
| GET | `/conversations/{id}/identities` | `CallingViewModel` (ACS identity map) |
| GET | `/urls/preview?url={url}` | `InlineDownloaderRequest` |
| GET | `/location/places?` | `VenuesRequest` |
| GET | `/presence/users/{id}`, `/presence/users`, PUT `/presence/status` | presence requests |
| GET | `/presence/groups/{id}/members` | `MembersFragment` (inline request) |
| GET | `/search?query=&from=&latitude=&longitude=&per_page=` | `DiscoverSearchFragment` |
| GET | `/search/popular?query=&from=&per_page=`, `/search/trending?...` | `DiscoverSearchFragment` |
| GET | `/search/directories?query=&from=`, `/search/directory/users?from=` | directory search requests |
| GET | `/matchups` | `GetMatchupsRequest`, `GetFootballMatchupsRequest` |
| GET | `/curated-media` | `CuratedMediaRequest` |
| GET | `/nonce` | `GetVerificationNonceRequest` |
| POST / GET / DELETE | `/copilot/sessions`, `/copilot/sessions/{id}/messages`, `/share`, `/feedback` | copilot requests |
| POST | `/copilot/card-impression`, `/copilot/study-sets/{id}/score` | copilot cards |
| GET | `/copilot/study-sets/{id}/leaderboard?groupId=` | `Endpoints.CopilotStudySets` |

Calls on `https://api.groupme.com/v4` (`getVersion4Host`):

| Method | Path | Class |
|---|---|---|
| PUT | `/messages/{id}` | `EditMessageRequest` (edit is v4, not v3) |
| GET | `/groups/{id}/messages/{id}`, `/direct_messages/{id}` | `SingleMessageRequest` |
| POST | `/conversations/{id}/events/rsvp?event_id=` | `PostRSVPRequest` (create branch) |
| POST | `/relationships/create`, `/relationships/import_contacts` | contacts |
| GET / DELETE | `/relationships/{id}`, `/relationships/batch/{id}` | contacts |
| GET | `/users/{share_token}/share_token/...` | `GetContactRequest` |
| POST / DELETE | `/contacts/sync`, `/contacts/waves/batch`, `/contacts/suggestions/{id}/wave|dismiss|impression` | contact ranking |
| PUT | `/pinned_conversations` | `UpdatePinnedConversationsRequest` |
| GET | `/requests`, `/requests/count` | `GetFindFriendsRequestsRequest`, `GetRequestsCountRequest` |
| GET | `/groups/{id}/members/results/{results_id}` | `AddMemberResultsRequest` |
| POST / GET | `/read_receipts` | `BatchReadReceiptPostRequest`, `GetReadReceiptsRequest` |
| POST | `/read_receipts/{id}` | `UpdateReadCursorRequest` |
| POST | `/emails/validate`, `/verifications/{id}/confirm`, `/users/create` | registration API |

---

# Promoting (and demoting) a member

Class: `com.groupme.android.group.UpdateRollRequest` ("Roll" is a typo for "Role").

```
POST https://api.groupme.com/v3/groups/{group_id}/members/{member_id}/update
Headers: X-Access-Token: <token>, Content-Type: application/json
Body:    {"role": "admin"}      // promote
         {"role": "user"}       // demote
```

- The URL is built exactly as `"https://" + Configuration.getVersion3Host() + "/groups/" + groupId + "/members/" + member.member_id + "/update"`.
- The HTTP method is `1` (POST).
- The body is one JSON field: `role` (`UpdateRollRequest.getBody()`).
- Callers pass the role string: `ContactSheet.makeAdmin` → `"admin"`, `ContactSheet.demoteAdmin` → `"user"`.
- Response handling (`UpdateRollRequest.parseResponse`): HTTP 200 and `meta.code == 200` → `Success`;
  `meta.code == 403` → `BadPermissions` (you are not an admin/owner); anything else → error.

Related member endpoints:

| Method | Path | Class / body |
|---|---|---|
| POST | `/groups/{group_id}/members/add` | `AddMemberRequest`, body `{"members": [...]}`; HTTP 202 means pending, the app then polls `members/results` |
| GET | `https://api.groupme.com/v4/groups/{group_id}/members/results/{results_id}` | `AddMemberResultsRequest` (v4 host), poll for add results |
| POST | `/groups/{group_id}/members/{member_id}/remove` | `RemoveMemberRequest`, no body |
| POST | `/groups/{group_id}/members/{member_id}/approval` | `PendingMembershipApprovalRequest`, body `{"approval": true}` |
| POST | `/groups/{group_id}/members/approvals` | `ProcessPendingMembersRequest` |
| GET | `/groups/{group_id}/members/approvals/{approval_id}` | `GetPendingMembershipStatusRequest` |
| GET | `/groups/{group_id}/members?filter=inactive` | `GetFormerMembersRequest` |
| POST | `/groups/{group_id}/memberships/update` | `UpdateMemberInfoRequest`, body `{"membership": {"nickname": ..., "avatar_url": ...}}` (self only) |
| POST | `/groups/{group_id}/memberships/destroy` | `LeaveGroupRequest` |
| POST | `/groups/{group_id}/memberships/activate` | `RejoinGroupRequest` |
| POST | `/groups/{group_id}/memberships/{member_id}/destroy?force=true` | `BanMemberRequest` |
| POST | `/groups/{group_id}/memberships/{member_id}/activate` | `UnbanMemberRequest` |
| GET | `/memberships/states?page=` | `GetMembershipStatesRequest` |
| POST | `/groups/{group_id}/change_owners` | `ChangeOwnerRequest`, body `{"requests": [{"group_id": ..., "owner_id": ...}]}` |

`role` values seen in code: `"admin"`, `"user"` (`MembersFragment` compares `"admin"`).

---

# All endpoints found in the app

Host version varies per class: see the correction section above. `{id}` = group id or conversation id.
Rows below show the path; the host is `/v3` only if the class is not in the tables above.

## Groups
| Method | Path | Class |
|---|---|---|
| GET | `/groups?page={n}&per_page={n}&omit=memberships&include=unread_count` | `Endpoints.Groups.getUrlWithoutMembers` (used by `ConversationUtils`) |
| GET | `/groups/{id}?include=unread_count` | `GetGroupRequest` |
| POST | `/groups` | `StartGroupRequest` |
| POST | `/groups/{id}/update` | `ModifyGroupRequest` |
| POST | `/groups/{id}/destroy` | `EndGroupRequest` |
| GET | `/groups/former` | `FormerGroupRequest` |
| GET | `/groups/{id}/preview/{share_code}` | `JoinGroupPreviewRequest` |
| POST | `/groups/{id}/join` | `JoinGroupRequest` |
| POST | `/groups/join_request/{group_id}/{token}` | `PostEventAndGroupJoinRequest` |
| DELETE | `/groups/{id}/revoke_join` | `UnSendJoinGroupRequest` |
| POST | `/groups/{id}/share_link/reset` | `ResetGroupLinkRequest` |
| POST | `/groups/{id}/clear_history` | `ClearHistoryRequest` |
| PUT | `/groups/{id}/settings` | `UpdateSystemMessageSettingsRequest` |
| PUT | `/groups/{id}/sports_team` | `SetSportsChatTeamRequest` |
| GET | `/groups/{id}/locations` | `GetGroupLocationsRequest` |
| POST | `/groups/{id}/locations` | `AddGroupLocationRequest` |
| DELETE | `/groups/{id}/locations/{location_id}` | `RemoveGroupLocationRequest` |
| GET | `/groups/{id}/gallery` | gallery (v3, `Endpoints.Gallery`) |
| GET | `/groups/{id}/likes`, `POST/DELETE /groups/{id}/likes/{like_id}` | group likes |
| GET | `/groups/pending_memberships` | `GetPendingRequestSummaryRequest` |
| GET | `/groups/{id}/pending_memberships` | `GetPendingMembersRequest` |
| POST | `/groups/suggestions` | `GroupSuggestionsRequest` |
| GET | `/groups/{id}/invited_members?page={n}` | `GetInvitedMembersRequest` |
| DELETE | `/groups/{id}/invited_members/{member_id}?invite_version={v}` | `UndoInvitedMemberRequest` |
| GET | `/groups/{id}/pinned_match` | `GetPinnedMatchRequest` |
| PUT | `/groups/{id}/pinned_match` | `PutPinnedMatchRequest` |
| DELETE | `/groups/{id}/pinned_match` | `DeletePinnedMatchRequest` |
| GET | `/matchups` | `GetMatchupsRequest`, `GetFootballMatchupsRequest` |

## Topics / subgroups
| Method | Path | Class |
|---|---|---|
| GET | `/groups/{id}/subgroups?include=unread_count` | `GetGroupTopicsRequest` |
| POST | `/groups/{id}/subgroups` | `CreateTopicRequest` |
| GET | `/groups/{id}/subgroups/{topic_id}?include=...` | `GetTopicRequest` |
| PUT | `/groups/{id}/subgroups/{topic_id}?include=...` | `ModifyTopicRequest` |
| DELETE | `/groups/{id}/subgroups/{topic_id}?include=...` | `DeleteTopicRequest` |
| POST | `/groups/{id}/subgroups/{topic_id}/mute` | `MuteTopicRequest` |
| POST/DELETE | `/groups/{id}/subgroups/{topic_id}/likes` | `TopicLikeIconRequest`, `TopicLikeIconResetRequest` |

(`Endpoints.Groups.getTopicUrl` = `/groups/{id}/subgroups/{topic_id}?include=unread_count`
or `?include=read_receipts` when unread sync is on.)

## Group invites
| Method | Path | Class |
|---|---|---|
| GET | `/group_invites/{invite_id}?invite_version={v}` | `GetGroupInviteDetailRequest` |
| POST | `/group_invites/{invite_id}/decline?invite_version={v}` | `DeclineGroupInviteRequest` |
| POST | `/invites/{token}/claim` | `ClaimInviteRequest` |

## Messages and direct messages
| Method | Path | Class |
|---|---|---|
| GET | `/groups/{id}/messages?limit=&before_id=&acceptFiles=true` | `GetMessagesRequest` |
| POST | `/groups/{id}/messages` | `PostMessageRequest` |
| GET | `/direct_messages?other_user_id={user_id}&limit=&acceptFiles=true` | `GetMessagesRequest` |
| POST | `/direct_messages` | `PostMessageRequest` |
| GET | `/groups/{id}/messages/{message_id}` | `SingleMessageRequest` |
| GET | `/direct_messages/{message_id}` | `SingleMessageRequest` |
| PUT | `/groups/{id}/messages/{message_id}` | `EditMessageRequest` |
| PUT | `/direct_messages/{message_id}` | `EditMessageRequest` |
| DELETE | `/groups/{id}/messages/{message_id}` | `DeleteMessageRequest` |
| GET | `/messages/{message_id}/media_attachments` | message attachments |
| POST | `/messages/{id}/pin` | `PinMessageRequest` |
| POST | `/messages/{id}/unpin` | `PinMessageRequest` |
| GET | `/pinned/groups/{id}/messages` | `HighlightsRequest` |
| GET | `/pinned/direct_messages?other_user_id=` | `HighlightsRequest` |
| GET | `/likes/mine`, `/likes/for_me`, `/likes?period=` | `HighlightsRequest` |
| GET | `/likes/direct_messages/mine?other_user_id=`, `/likes/direct_messages/for_me?other_user_id=` | `HighlightsRequest` |
| POST | `/messages/{id}/like` , `/messages/{id}/unlike` | `GroupLikeIconRequest` (`ACTION_LIKE` / `ACTION_UNLIKE`) |
| GET | `/messages/{id}/reactions` | `GetReactionsListRequest` |
| POST | `/messages/{id}/reactions` | `ReactionRequest` |
| POST | `/groups/{id}/messages/{id}/like` (composite `{id1}+{id2}` ids) | `Endpoints.Messages.postFavoritesUrl` |

## Chats, conversations, read state
| Method | Path | Class |
|---|---|---|
| GET | `/chats?page={n}&per_page={n}&include=unread_count` | `Endpoints.Chats.getUrl` |
| DELETE | `/chats/{id}` | `DeleteChatRequest` |
| POST | `/chats/{id}/approve` | `ApproveMessageRequest` |
| POST | `/conversations/mark_all_read` | `MarkAllReadV4Request` |
| GET | `/conversations/unread_count` | conversation unread count |
| POST | `/read_receipts` (v2 for `ReadReceiptRequest`, v4 for `BatchReadReceiptPostRequest`) | read receipts |
| GET | `/read_receipts` (v4) | `GetReadReceiptsRequest` |
| POST | `/read_receipts/{id}` (v4) | `UpdateReadCursorRequest` |
| PUT | `/pinned_conversations` (v4) | `UpdatePinnedConversationsRequest` |
| GET | `/conversations/{id}/events/list?limit=100&last_event_id=&end_at=` | `Endpoints.Events.listUrl` |
| POST | `/conversations/{id}/events/create` | `EventCreateRequest` |
| POST | `/conversations/{id}/events/update?event_id=` | `Endpoints.Events.updateUrl` |
| DELETE | `/conversations/{id}/events/delete?event_id=` | `Endpoints.Events.deleteUrl` |
| POST | `/conversations/{id}/events/rsvp?event_id=` (v4) | `PostRSVPRequest` |
| DELETE | `/conversations/{id}/events/rsvp/delete?event_id=` | `DeleteRSVPRequest` |
| GET | `/events/series?series_id=`, `/conversations/{id}/events/show?event_id=` | event helpers |
| GET | `/conversations/{id}/gallery?acceptFiles=true` | `Endpoints.Gallery.getUrlBuilder` |

## Albums and media
| Method | Path | Class |
|---|---|---|
| POST | `/conversations/{id}/albums/create` | `PostAlbumCreateRequest` |
| PUT | `/conversations/{id}/albums/update` | `UpdateAlbumRequest` |
| GET | `/conversations/{id}/albums/{album_id}` | `GetAlbumDetailsRequest` |
| GET | `/conversations/{id}/albums/{album_id}/media` | `GetAlbumMediaRequest` |
| POST | `/conversations/{id}/albums/media` | `PostAddMediaToAlbumRequest` |
| POST | `/conversations/{id}/albums/media/detach` | `DetachMediaFromAlbumRequest` |
| POST | `/conversations/{id}/albums/media/delete` | `DeleteMediaRequest` |
| PUT | `/conversations/{id}/albums/media/update?album_id=` | `PostAlbumMediaViewCountRequest` (view count) |
| GET | `/conversations/{id}/album/unfurl` | `GetAlbumUnfurlRequest` |
| GET | `/curated-media` (v1) | `CuratedMediaRequest` |
| POST | `https://m.groupme.com/uploads` | `MediaUploadUrlRequest` |
| GET | `https://file.groupme.com/v1/{id}/fileData/{file_id}` | `DocumentMetadataRequest`, `Endpoints.Documents` |
| GET | `https://file.groupme.com/v1/{id}/files/{file_id}` | `Endpoints.Documents.getDownloadUrl` |
| POST | `https://file.groupme.com/v1/{id}/{name}` | `Endpoints.Documents.getDocumentUploadUrl` |

## Polls
| Method | Path | Class |
|---|---|---|
| POST | `/poll/{conversation_id}` | `CreatePollRequest` |
| GET | `/poll/{poll_id}?continuation_token=` | `PollRefreshRequest` |
| POST | `/poll/{poll_id}/end` | `EndPollRequest` |
| POST | `/poll/{poll_id}/vote` (multi-vote) | `CastMultiVoteRequest` |

## Calling (all on the v1 host)
| Method | Path |
|---|---|
| POST | `/conversations/{id}/call/token/refresh` |
| POST | `/conversations/{id}/call/heartbeat` |
| POST | `/conversations/{id}/call/disconnect` |
| POST | `/call/disconnect` |
| GET | `/conversations/{id}/identities` |

## Users, profile, settings
`v3` unless tagged.
| Method | Path | Class |
|---|---|---|
| GET | `/users/me` | `GetUserProfileRequest`, `EmailVerificationProfileRequest` |
| GET | `/users/{user_id}` (v2) | `UserInfoRequest` |
| POST | `https://v2.groupme.com/users/{user_id}` | `UpdateProfileRequest` |
| GET | `/users/{share_token}/share_token/...` (v4) | `GetContactRequest` |
| POST | `/users/me/settings` | `UpdateUserSettingsRequest` |
| POST | `/users/password` | `ChangePasswordRequest` |
| POST | `/users/sms_mode` , DELETE `/users/sms_mode/delete` | `SmsModeRequest` |
| POST | `/users/features/share` | `UpdateProfileShareStatusRequest` |
| POST | `/users/create` (v4) | `UserCreateRequest` |
| GET | `/users/features/share` | share feature flag |
| POST | `/user/evict` | `DeleteAccountRequest` |
| POST | `/user/mfa` (enable/disable) | `EnableMultiFactorAuthRequest`, `DisableMultiFactorAuthRequest` |
| POST | `/user/mfa/channel` | `CreateMfaChannelRequest` |
| POST | `/access_tokens` (v2) | `LoginRequest`, `MfaLoginRequest` |
| POST | `/access_tokens/current/destroy` (v2) | `InvalidateSessionRequest` |
| POST | `/installations` | `InstallationRequest` |
| POST | `/push_registrations/destroy` (v2) | `UnregisterGroupmePushRequest` |
| PUT | `/presence/status` , GET `/presence/users/{id}` , GET `/presence/users` (v1) | presence classes |
| GET | `/blocks?user={id}` , POST/DELETE `/blocks?user={id}` | `BlockUserRequest` |
| POST | `/phone_number_changes` , POST `/phone_number_changes/{id}/confirm` (v2) | phone change |
| POST | `/verifications/initiate/email` , `/verifications/confirm/email` | email verify |
| POST | `/verifications/initiate/phone` | phone verify |
| POST | `/verifications/initiate` , `/verifications/{id}/confirm` | MFA |
| POST | `/verifications/initiate_dob` , `/verifications/{id}/verify/dob` , `/verifications/{id}/confirm/dob` | age / DOB |
| GET | `/nonce` (v1) | `GetVerificationNonceRequest` |

## Relationships / contacts (all on `api.groupme.com/v4`)
| Method | Path | Class |
|---|---|---|
| GET | `/relationships?since=&include_blocked=true` | `Endpoints.Relationships.getUrl` |
| POST | `/relationships/create` | `AddContactRequest` |
| POST | `/relationships/import_contacts` | `ImportContactsRequest` |
| DELETE | `/relationships/{id}` | `RemoveContactRequest` |
| GET | `/relationships/batch/{id}?is_active_last_30_days=true` | `Endpoints.Relationships.getBatchResultsUrl` |
| POST | `/contacts/sync` , DELETE `/contacts/sync` | `SyncContactsRequest`, `DeleteSyncedContactsRequest` |
| POST | `/contacts/waves/batch` | `BatchWaveContactsRequest` |
| POST | `/contacts/suggestions/{id}/wave`, `/dismiss`, `/impression` | contact ranking |

## Directories (school / campus)
| Method | Path |
|---|---|
| GET | `/directories/{id}` , `/directories/{id}/preview/{token}` |
| POST | `/directories/search` |
| GET | `/directories/recommend` , GET `/directories/user/membership` |
| PUT | `/directories/user/membership` (profile) , DELETE `/directories/{id}/membership` |
| PUT | `/directories/user/majors` |
| POST | `/directories/{id}/verifications` , GET `/directories/verifications/{id}` |
| GET | `/search/directories?query=&from=`, `/search/directory/users?from=` |
| GET | `/categories/{id}/groups?page=` |
| GET | `/groups/{id}/preview` (discoverable) |
| GET | `/directories/user/major`, `/directories/user/majors` (major list) |
| GET | v1 `/location/nearby?latitude=&longitude=` |
| GET | `/location/places?` (venues) |
| GET | `/directories/search`, `/directories/events`, `/directories/sports` groups (discover) |

## Where Discover lives in the app

Discover is the fourth bottom-bar tab. It is not a separate app area.

| Part | Location |
|---|---|
| Bottom tab id | `R.id.bottom_discover` (`HomeActivity.java` line 445, icons `discover_icon_deselected`) |
| Tab open call | `HomeActivity.loadDiscoverFragment(...)`, then `loadFragmentWithCorrectAnimation(DiscoverHomeFragment.class, bundle, ".group.directory.DirectoryHomeFragment", ...)` (line 869) |
| Main screen | `com.groupme.android.group.directory.DiscoverHomeFragment` (`jadx_out5`) |
| Data logic | `com.groupme.android.group.directory.DiscoverViewModel` (`loadDiscoverableGroups`) |
| Search screen | `...group.directory.search.DiscoverSearchFragment` |
| Group preview | `...group.directory.search.DiscoverGroupPreviewFragment` |
| "See more" list | `...group.directory.search.DiscoverSeeMoreActivity`, `...group.directory.discover.CategoryGroupsActivity` |
| Layout models | `...group.directory.search.models.*`, adapter `DiscoverHomeAdapter` |
| Sports carousels | `...group.directory.sports.discover.*` (FIFA, American football) |
| Empty chat list button | `ConversationListEmptyStateView` sets `R.id.bottom_discover` and loads the same fragment |
| Tab on/off switch | ECS flag `enable-campus-connect-tab` (`HomeActivity` line 1399) |

Exact URLs (production host is `groupme.com`, so `getVersion1Host()` = `api.groupme.com/v1`):

| Screen | Exact URL |
|---|---|
| Discover home, no location | `https://api.groupme.com/v1/search?per_page=16` |
| Discover home, with location | `https://api.groupme.com/v1/search?latitude=<lat>&longitude=<lon>&per_page=16` |
| Popular list | `https://api.groupme.com/v1/search/popular?from=<n>&per_page=12` , with query: `https://api.groupme.com/v1/search/popular?query=<q>&from=<n>&per_page=12` |
| Trending list | `https://api.groupme.com/v1/search/trending?from=<n>&per_page=12` , with query: `https://api.groupme.com/v1/search/trending?query=<q>&from=<n>&per_page=12` |
| Nearby list | `https://api.groupme.com/v1/search/nearby?from=<n>&latitude=<lat>&longitude=<lon>&per_page=12` , with query: `https://api.groupme.com/v1/search/nearby?query=<q>&from=<n>&latitude=<lat>&longitude=<lon>&per_page=12` |
| Directory search | `https://api.groupme.com/v1/search/directories?from=<n>&per_page=<n>` , with query: `https://api.groupme.com/v1/search/directories?query=<q>&from=<n>&per_page=<n>` |
| Category (pill) groups | `https://api.groupme.com/v3/categories/<category_id>/groups?page=<n>&per_page=<n>` |

These are all GET requests. The session token goes in a header, not in the URL.

Discover calls these endpoints:

| Method | Path | Class |
|---|---|---|
| GET | v1 `/search?per_page=16`, `/search?latitude=&longitude=&per_page=16` | `DiscoverViewModel.loadDiscoverableGroups` (inline request) |
| GET | v1 `/search/popular?query=&from=&per_page=12`, `/search/trending?...` | `DiscoverSearchFragment` (inline request) |
| GET | v1 `/search/directories?query=&from=&per_page=`, `/search/directory/users?from=` | `SearchDirectoryGroupsRequest`, `SearchCampusDirectoryUsersRequest` |
| GET | v3 `/categories/{id}/groups?page=&per_page=` | `GetCategoryGroupsRequest` (pill categories) |
| GET | `/groups/{id}/preview` | `GetDiscoverableGroupPreviewRequest` |
| GET | `/directories/recommend`, `/directories/{id}` | `RecommendDirectoryRequest`, `GetDirectoryDetailsRequest` |

## Copilot
| Method | Path |
|---|---|
| POST / GET / DELETE | `/copilot/sessions` , `/copilot/sessions/{id}` |
| POST | `/copilot/sessions/{id}/messages` |
| POST | `/copilot/sessions/{id}/share` , `/copilot/sessions/{id}/feedback` |
| POST | `/copilot/card-impression` |
| POST | `/copilot/study-sets/{id}/score` (v1 host) |
| GET | `/copilot/study-sets/{id}/leaderboard?groupId=` (v1 host) |
| GET | `/messages/{id}/draft` (Coco summarization) |

## Recaps / highlights
| Method | Path |
|---|---|
| GET | `/recaps` , `/recaps/{id}` , `/recaps/{id}/latest` |
| POST | `/recaps/schedule` |

## Registration / login (v3 + v2)
| Method | Path |
|---|---|
| POST | `/registrations/email_create` |
| POST | `/registrations/phone_create` , `/registrations/phone/verify` |
| POST | `/registrations/age/verify` |
| POST | `/registrations/{id}/send_pin` , `/confirm` , `/confirm_new` |
| POST | `/registrations/facebook_create` , `/registrations/google` , `/registrations/google_plus` , `/registrations/microsoft` , `/registrations/microsoft_sso` |
| POST | `/registrations/change_number` |
| POST | `/emails/validate` |
| POST | `/email_password_resets` |
| POST | `v2.groupme.com/v2/registrations/{id}` (registration update) |

---

## Hidden or easy-to-miss endpoints

These are not part of the normal REST map. Most do not use the `/v3` host or do not
use `X-Access-Token` at all.

| Kind | URL | Where |
|---|---|---|
| WebSocket push | `wss://push.groupme.com:443/faye` (Faye/Bayeux) | `com.groupme.android.push.FayeService`; channel for Copilot: `/copilot/session/{user_id}/{session_id}` |
| Media upload | `https://m.groupme.com/uploads` | `MediaUploadUrlRequest`, then PUT the bytes to the returned URL |
| File download | `https://file.groupme.com/v1/{id}/files/{file_id}` | `Endpoints.Documents.getDownloadUrl` |
| File upload | `https://file.groupme.com/v1/{id}/{name}` | `Endpoints.Documents.getDocumentUploadUrl` |
| Power-ups catalog | `https://powerup.groupme.com/powerups` | `Endpoints.PowerUps.getUrl` |
| Power-up purchases | `https://powerup.groupme.com/purchases` | `Endpoints.PowerUps.getPurchasesUrl` |
| Abuse report (web) | `https://web.groupme.com/abuse_report?group_id=|user_id=|message_id=&langCode=&mode=&token={access_token}` | `Endpoints.Report` — the token is put in the URL |
| Feature flags | `https://config.edge.skype.com/config/v1` | `ECSManager`, `ExperimentationManager` (Microsoft ECS) |
| Event effects asset | `https://cdn.groupme.com/assets/event-effects.json` | `Endpoints.Groups.getEventEffectsUrl` |
| Image/video search | `https://media-proxy.groupme.com/json.aspx?Sources=image|video&Query=` | `BingImageRequest`, `BingVideoRequest` (staging: `media-proxy.groupme-b.com`) |
| GIF search | `https://api.giphy.com/v1/gifs/search?...` | `GiphySearchRequest` (Giphy key in the app) |
| Feedback survey | `https://go.skype.com/groupme.feedback`, `https://go.skype.com/groupme.nps` | `Endpoints.Feedback` (staging: `qago.skype.net`) |
| Telemetry | `https://mobile.events.data.microsoft.com/OneCollector/1.0/`, `https://{us,eu,au,de,jp}.pipe.aria.microsoft.com/Collector/3.0/`, `https://in.appcenter.ms` | Microsoft AppCenter / Aria SDKs |
| Sticker assets | `https://s3.amazonaws.com/powerups/emoji/{pack}/sticker/{dpi}/{id}.png` | `Endpoints.PowerUps.getEmojiStickerUrl` |
| Images | `http://i.groupme.com`, `https://i-staging.groupme.com` | `ImageLoader`, `CocoConfig` |
| Shared documents | `https://s.groupme.com/` (link in message text) | `DocumentUtils` |

Group mute is split across hosts. "Mute all" for a group is
`POST /groups/{id}/memberships/mute_all` or `/unmute_all` on the **v3** host.
Mute of your own membership is `POST /groups/{id}/memberships/mute` or `/unmute`
on the **v2** host. Topic mute is `POST /groups/{id}/subgroups/{topic_id}/mute` on v3.
All send `{"duration": <minutes>}` or `{"recap_enabled": true}`
(`MuteGroupRequest.getBody`).

There is no `admin`, `internal`, `debug`, `beta` or `graphql` path prefix in the code.
There is also no separate `promote` path: promotion is the role update shown above.

## Notes and limits

- Every GroupMe request class extends `BaseRequest` / `BaseAuthenticatedRequest`
  (Volley). The host comes from one of the four `Configuration` getters; see
  "Correction: not all calls use `/v3`" and `tools/host_map.py`.
- I listed only paths that appear in the decompiled code. Rows marked with several
  paths are classes that pick a path at runtime (for example group vs direct message).
- Some constructors did not decompile fully ("Method not decompiled"); there I read
  the smali comment block and the `const` values in it. Method letters are reliable
  where `super(...)` is visible.
- The APK has no `resources.arsc` and no `AndroidManifest.xml`, so the package name
  and versionName could not be read from resources; the file name says 16.42.3.
