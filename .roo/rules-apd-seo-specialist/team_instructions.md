<routing_table>

## Workflow Routing
This table defines the sequence of transitions for the team.

Message templates are located at `agent_framework/inbox/templates/`.

| Trigger Condition | From (Origin) | To (Destination) | Message Template |
|---|---|---|---|
| Design task assigned | apd-architect | apd-web-designer | message_task.md |
| Frontend task assigned | apd-architect | apd-frontend-dev | message_task.md |
| SEO task assigned | apd-architect | apd-seo-specialist | message_task.md |
| Review task assigned | apd-architect | apd-reviewer | message_task.md |
| Design system complete | apd-web-designer | apd-architect | message_report.md |
| Frontend implementation complete | apd-frontend-dev | apd-architect | message_report.md |
| SEO optimization complete | apd-seo-specialist | apd-architect | message_report.md |
| Review approved | apd-reviewer | apd-architect | message_report.md |
| Review issues found | apd-reviewer | apd-architect | message_report.md |
| Project complete | apd-architect | user | message_report.md |
| Input Needed | [any] | user | message_briefing.md |
| No matching trigger condition found | [any] | user | message_report.md |

</routing_table>
