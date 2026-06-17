# Nanovate HTML/CSS Component Library

This folder converts the React dashboard UI into reusable static HTML/CSS components.

The React app remains unchanged. These files are intended for copy/paste reuse, static templates, or handoff to another project that does not use React.

## Structure

```text
HTML_COMPONENTS/
  assets/
  styles/
    tokens.css
    base.css
  components/
    atoms/
      index.html
      atoms.css
      avatar.html
      badge.html
      button.html
      file-upload.html
      input.html
      progress-bar.html
      select.html
      slider.html
      tab-bar.html
      textarea.html
      toggle.html
      typography.html
    molecules/
      index.html
      molecules.css
    layout/
      index.html
      layout.css
    feature-cards/
      index.html
      feature-cards.css
    agent-panels/
      index.html
      agent-panels.css
    modals/
      index.html
      modals.css
    icons/
      index.html
      icons.css
    empty-states/
      index.html
      empty-states.css
    workflow-builder/
      index.html
      workflow-builder.css
    speech/
      index.html
      speech.css
    auth-legal/
      index.html
      auth-legal.css
    niva/
      index.html
      niva.css
      widget.html
      panel.html
      message-item.html
      icons.html
  templates/
    dashboard/
      index.html
      dashboard.css
    landing-page/
      index.html
      landing-page.css
```

## How To Use

Open any `index.html` file directly in the browser.

For reuse, copy the component HTML block and include its CSS file plus the shared files:

```html
<link rel="stylesheet" href="styles/base.css">
```

Most component CSS files already import `base.css`, and `base.css` imports `tokens.css`.

## React To Static Mapping

| React source | Static location |
| --- | --- |
| `src/components/atoms/Button.tsx` | `components/atoms/button.html` |
| `src/components/atoms/Avatar.tsx` | `components/atoms/avatar.html` |
| `src/components/atoms/Badge.tsx` | `components/atoms/badge.html` |
| `src/components/atoms/Input.tsx` | `components/atoms/input.html` |
| `src/components/atoms/Textarea.tsx` | `components/atoms/textarea.html` |
| `src/components/atoms/Select.tsx` | `components/atoms/select.html` |
| `src/components/atoms/Toggle.tsx` | `components/atoms/toggle.html` |
| `src/components/atoms/ProgressBar.tsx` | `components/atoms/progress-bar.html` |
| `src/components/atoms/Slider.tsx` | `components/atoms/slider.html` |
| `src/components/atoms/TabBar.tsx` | `components/atoms/tab-bar.html` |
| `src/components/atoms/FileUpload.tsx` | `components/atoms/file-upload.html` |
| `src/components/atoms/Typography.tsx` | `components/atoms/typography.html` |
| `src/components/molecules/StatCard.tsx` | `components/molecules` |
| `src/components/molecules/TokenWidget.tsx` | `components/molecules` and `components/layout` |
| `src/components/molecules/StatSummaryCard.tsx` | `components/molecules` |
| `src/components/molecules/ChartWidget.tsx` | `components/molecules` |
| `src/components/molecules/AgentsWidget.tsx` | `components/molecules` |
| `src/components/molecules/PaginatedTable.tsx` | `components/molecules` |
| `src/components/molecules/RecentGenerationsCard.tsx` | `components/molecules` |
| `src/components/molecules/UsageThisMonthCard.tsx` | `components/molecules` |
| `src/layouts/DashboardLayout.tsx` | `components/layout` and `templates/dashboard` |
| `src/pages/dashboard/Home.tsx` | `templates/dashboard` and `components/molecules` |
| `src/pages/dashboard/ChatAgents.tsx` | `components/feature-cards`, `components/agent-panels`, and `components/empty-states` |
| `src/pages/dashboard/chat-agents/AgentCard.tsx` | `components/feature-cards` |
| `src/pages/dashboard/chat-agents/AgentOverviewPanel.tsx` | `components/agent-panels` |
| `src/pages/dashboard/chat-agents/TestChatPanel.tsx` | `components/agent-panels` |
| `src/pages/dashboard/chat-agents/TemplateModal.tsx` | `components/modals` and `components/agent-panels` |
| `src/pages/dashboard/chat-agents/TemplateSelectionPage.tsx` | `components/agent-panels` |
| `src/pages/dashboard/chat-agents/AgentFormPage.tsx` | `components/auth-legal` form patterns and `components/atoms` |
| `src/pages/dashboard/chat-agents/integrations/WhatsAppModal.tsx` | `components/modals` |
| `src/pages/dashboard/chat-agents/integrations/TelegramModal.tsx` | `components/modals` |
| `src/pages/dashboard/chat-agents/integrations/MessengerModal.tsx` | `components/modals` |
| `src/pages/dashboard/VoiceAgents.tsx` | `components/feature-cards`, `components/agent-panels`, and `components/empty-states` |
| `src/pages/dashboard/voice-agents/VoiceAgentCard.tsx` | `components/feature-cards` |
| `src/pages/dashboard/voice-agents/VoiceAgentOverviewPanel.tsx` | `components/agent-panels` |
| `src/pages/dashboard/voice-agents/VoiceAgentFormPage.tsx` | `components/auth-legal` form patterns and `components/atoms` |
| `src/pages/dashboard/voice-agents/VoiceAgentTestPage.tsx` | `components/agent-panels` |
| `src/pages/dashboard/voice-agents/VoiceTemplateSelectionPage.tsx` | `components/agent-panels` |
| `src/pages/dashboard/voice-agents/integrations/TwilioModal.tsx` | `components/modals` |
| `src/pages/dashboard/Workflows.tsx` | `components/feature-cards`, `components/workflow-builder`, and `components/empty-states` |
| `src/pages/dashboard/workflows/WorkflowCard.tsx` | `components/feature-cards` |
| `src/pages/dashboard/workflows/nodeIcon.tsx` | `components/workflow-builder` node icon patterns |
| `src/pages/dashboard/workflows/WorkflowBuilderPage.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/WorkflowRunsPage.tsx` | `components/molecules` table patterns |
| `src/pages/dashboard/workflows/WorkflowsTemplatesPage.tsx` | `components/agent-panels` template patterns |
| `src/pages/dashboard/workflows/builder/WorkflowCanvas.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/NodePickerPanel.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/TriggerPickerPanel.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/TemplatesPickerPanel.tsx` | `components/agent-panels` template patterns |
| `src/pages/dashboard/workflows/builder/InspectorPanel.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/AIChatPanel.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/EmptyBuilderState.tsx` | `components/workflow-builder` canvas empty state patterns |
| `src/pages/dashboard/workflows/builder/nodes/BaseNode.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/nodes/TriggerNode.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/nodes/ActionNode.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/workflows/builder/nodes/BranchNode.tsx` | `components/workflow-builder` |
| `src/pages/dashboard/stt/SttUploadDropzone.tsx` | `components/feature-cards` |
| `src/pages/dashboard/stt/SttSummariesTable.tsx` | `components/speech` |
| `src/pages/dashboard/stt/RecentSttItem.tsx` | `components/molecules` |
| `src/pages/dashboard/tts/TtsGenerationsTable.tsx` | `components/speech` |
| `src/pages/dashboard/tts/RecentTtsItem.tsx` | `components/molecules` |
| `src/pages/dashboard/TextToSpeech.tsx` | `components/speech` |
| `src/pages/dashboard/SpeechToText.tsx` | `components/speech` |
| `src/components/billing/ManageSubscriptions.tsx` | `components/feature-cards` |
| `src/components/icons/CurrencyIcon.tsx` | `components/icons` |
| `src/pages/dashboard/Billing.tsx` | `components/feature-cards` and `components/modals` |
| `src/pages/dashboard/BillingSuccess.tsx` | `components/modals` success state |
| `src/pages/dashboard/Placeholder.tsx` | `components/empty-states` |
| `src/pages/dashboard/Settings.tsx` | `components/auth-legal` settings sections |
| `src/pages/dashboard/settings/components/DeleteAccountModal.tsx` | `components/modals` |
| `src/pages/auth/components/RightSide.tsx` | `components/feature-cards` |
| `src/pages/auth/Login.tsx` | `components/auth-legal` |
| `src/pages/auth/Register.tsx` | `components/auth-legal` |
| `src/pages/auth/ResetPassword.tsx` | `components/auth-legal` |
| `src/pages/auth/VerificationCode.tsx` | `components/auth-legal` |
| `src/pages/auth/AuthCallback.tsx` | `components/modals` loading/success patterns |
| `src/pages/legal/LegalLayout.tsx` | `components/auth-legal` |
| `src/pages/legal/PrivacyPolicy.tsx` | `components/auth-legal` |
| `src/pages/legal/TermsOfService.tsx` | `components/auth-legal` |
| `src/pages/legal/DataDeletion.tsx` | `components/auth-legal` |
| `src/components/niva/NivaWidget.tsx` | `components/niva/widget.html` |
| `src/components/niva/NivaPanel.tsx` | `components/niva/panel.html` |
| `src/components/niva/NivaMessageItem.tsx` | `components/niva/message-item.html` |
| `src/components/niva/icons.tsx` | `components/niva/icons.html` |

## Templates

The templates show how the components combine into full static pages:

- `templates/dashboard/index.html`: dashboard shell plus stat cards, usage chart, and agent list.
- `templates/landing-page/index.html`: landing page built from the same design tokens, buttons, cards, and dashboard preview asset.

## Notes

React data, hooks, routing, and API calls were replaced with static placeholder content.

Interactive behavior that was React-specific, such as dropdown state, routing, and API loading, is represented visually. Add small JavaScript only where a static site needs real behavior.

`src/components/PrivateRoute.tsx` is an auth/routing guard and has no standalone static HTML/CSS version.
