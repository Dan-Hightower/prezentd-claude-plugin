---
name: get-started
description: Find financial advisor templates, set up or connect a firm and its brand, personalize and save a reusable template in chat, then create a separate client deliverable through the guided Prezentd workspace.
---

For new users asking for financial advisor templates or help setting up, call
`open_workspace` with `templateSetup: {}`. This opens the guided account → brand →
library → personalize → save → client-copy journey. Existing users supplying a
meeting transcript keep the primary work-a-meeting flow; do not force the setup wizard.

Account creation uses the existing secure Prezentd signup, workspace bootstrap,
website extraction. Trial activation is deliberately deferred until personalization. Connector entry skips the optional marketing
quiz, sales-process tour and calendar tour so the advisor can get to templates.
It does not skip authentication, trial terms, subscription checks or pilot access.
The native account flow returns a clear instruction to resume this conversation.
The side panel retains template choices. Call `get_workspace_status` to connect the account after signup; a public welcome read alone does not link OAuth. Refresh with the same templateSetup
references after setup; never create a second firm because session activation lagged.
If connector access is denied, explain that the firm needs pilot enablement;
do not tell the advisor to create another account.

The side panel reviews the brand and lets admins save firm name/colors with the
same brand action as the main app; logos, disclosures and other settings remain
intact. Logo uploads use the existing native brand editor. After brand review,
the library opens directly rather than showing the general Firm Brain dashboard.

Before trial activation, setup can read/update the firm’s own brand and browse
public starter layouts. The projection returns templateSetup.trialRequired.
It cannot read client records, existing private drafts or saved firm templates,
and cannot create/update/save materials. Native logo editing uses the connector
setup brand page, so it does not bounce into the subscription-gated app.

Require trial activation only when the advisor chooses to personalize a template.
The panel’s “Start trial to personalize” action opens the existing trial setup at
that point, retaining brand and selection. Once activated, it reads “Personalize firm template”. After activation, refresh status with the
same references and require trialRequired: false before create_material_draft.
Never create a trial through an invented tool or imply that browsing/branding
requires payment. The native checkout retains its existing terms and controls.

A template selection updates context. The explicit “Personalize firm template” button
sends the advisor's chosen template to this conversation. Then:
1. Retrieve branding, voice and process. Read the chosen template's native files
   and recipe, then `create_material_draft` as GENERAL firm material (omit clientId).
   Carry `templateSetup` on create/update/save and status calls, preserving its
   templateId and brandReviewed value. Keep the returned versionId in status calls.
2. Personalize in this conversation. Ask missing questions here. Remove all
   fictional example names, dates, goals and firm claims. Follow the formatting
   contract; do not invent advice, calculations or credentials.
3. Obtain explicit review of the current revision here, then save with destination
   `template`, an accurate recipe and client-fact acknowledgment. A click on a
   template card is not approval to save. Record the actual returned savedTemplateId
   in templateSetup and refresh the version/selection so the wizard shows success.
4. The advisor can now choose or create a household and use the saved firm template.
   Create a NEW client-bound draft using savedTemplateId as templateId. Retain
   templateSetup.savedTemplateId, the clientId and NEW versionId. Never retarget
   the general draft or edit the saved template while implementing it for a client.
   Ask for client inputs and final approval here, then save destination deliverable.

If the host cannot accept a user-initiated panel message, the panel shows the
exact handoff text to type in chat; continue with the same template reference.
Public previews and file reads work before signup for the three reviewed existing
starters; browse/read does not invoke generation. Saving requires an enabled firm.
Do not invent additional starters or claim sample facts belong to the advisor.

The workspace supplies native signup/setup links. Use Prezentd's existing
onboarding and actual trial offer. Do not promise unlimited work or an included
real-client build merely because a native onboarding sample is credit-free. The advisor
can configure branding/process incrementally in the existing product.

Keep the original task available in the conversation while the advisor signs in
or sets up their firm. After they return, refresh `open_workspace` or
`get_workspace_status` using the original selected record references. If the
panel was remounted, keep using the original transcript in this conversation;
do not copy it into a panel form or ask for it again when it is already available.
Collect dates, goals, questions and confirmations here. No client transcript is sent to Prezentd's storage before an
authenticated process_meeting request.

Existing-material intake and historical meetings use the workspace's native
builder/import links. Do not promise lossless PowerPoint import or assume an
existing prospect workspace was claimed. If the advisor has a prepared-workspace
invitation, finish its existing native claim flow before connecting the firm;
never claim a workspace through an invented MCP tool. Resume using the actual connection,
workspace, subscription and operation state returned by tools.
