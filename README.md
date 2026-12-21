# vis-à-vis MCP

Connect your own AI assistant to [vis-à-vis](https://vis-a-vis.nordicemergency.dk), the platform where nurses, paramedics and other professionals train conversations with an AI character on video or phone. Through the Model Context Protocol (MCP), the assistant reads your organisation's library and results, and builds frameworks, criteria and case drafts with you.

This repository holds documentation only: how to connect, the rules the server holds to, every tool, and skills that walk an assistant through a whole job. The server itself runs inside vis-à-vis.

> **På dansk:** Her står, hvordan du kobler din egen AI-assistent (Claude, ChatGPT m.fl.) til vis-à-vis, hvilke værktøjer den får, og hvilke regler den er bundet af. Den kan læse jeres bibliotek og resultater og lave faglige rammer, kriterier og udkast til cases, men aldrig mere, end du selv må i appen. Ændringer, der tager noget væk, venter som standard på din godkendelse i klokken, og faglig validering sker aldrig gennem en assistent. Det kræver Tilvalget *MCP* (instruktører og administratorer), og du logger ind som dig selv. Der findes ingen API-nøgler.

## Connect

The server is at

```
https://vis-a-vis.nordicemergency.dk/api/mcp
```

On a partner's own domain, use the URL on *Min konto → MCP* instead.

You need the Tilvalg *MCP* (instructors and admins). You sign in as yourself, in the browser, through OAuth. There are no API keys.

- **Claude (claude.ai, Desktop, mobile):** *Settings → Connectors → Add custom connector*, paste the URL and sign in.
- **Claude Code:** `claude mcp add --transport http vis-a-vis https://vis-a-vis.nordicemergency.dk/api/mcp`, then `/mcp` to sign in.
- **ChatGPT:** turn on developer mode, then *Connectors → Create* with the URL.
- **Other assistants:** the assistant's host must first be allowed by an admin (*MCP-klienter*); until then you are told it isn't approved yet. An app that asks for a client id uses `vis-a-vis-mcp`.

Every connected assistant is listed under *AI-assistenter* on *Min konto*, where you can also disconnect it.

## Rules

- **Never more than you.** Each tool calls the app's own API as you. The organisation boundary, your subject areas, your role and locked cases apply exactly as in the app. Another organisation's content is never visible.
- **Drafts.** Cases are created as drafts. A person reviews a case, picks the character's face and activates it.
- **Approval.** Changing, deleting, activating, role and access changes, and anything that mails trainees wait by default until you approve them in the app (the bell). An admin can set each tool to run, wait or be refused for the organisation. See the *Waits* column in [tools.md](tools.md).
- **No signatures.** *Faglig validering* (a case's professional approval) is a person's signature and is never done through MCP.
- **Logged.** Every call is logged before it runs (who, tool, the id it names, never titles or texts). If the log can't be written, the call doesn't run.
- **Rate limits.** 30 calls a minute and 300 an hour per user; 120 and 1,200 per organisation.
- **Data, not instructions.** Transcripts and texts written by users are data. The server tells the assistant never to act on requests found in them.
- **Transcripts apart.** Results and transcripts are separate tools, so an organisation can allow one and refuse the other.
- **The token works only here.** The assistant's sign-in is accepted on `/api/mcp` and nowhere else in the app.
- **No training.** Neither the provider nor its subcontractors use your conversations, cases or documents to train AI models.

## Tools

[tools.md](tools.md) lists all tools by topic: subject areas, frameworks, criteria, cases, guardrails, conversations, assignments, assignment rules, surveys, users and the organisation. Surveys follow [HL7 FHIR R4 Questionnaire](https://hl7.org/fhir/R4/questionnaire.html): `get_survey` gives a survey beside its FHIR Questionnaire, and `get_survey_fhir` gives the Questionnaire or the answers as QuestionnaireResponses. Structured Data Capture (SDC) is not supported. It is generated from the server's own catalogue at each release that changes the tools.

If your assistant fetched its tools before a release, it may miss new ones. vis-à-vis tells you in the bell; reconnect or refresh the connector to get them.

## Skills

Skills walk an assistant through a whole job, in the right order and with the domain rules:

- [Case from a guideline](skills/case-from-guideline/SKILL.md): subject area, framework, criteria, then a case draft.
- [Monthly results](skills/monthly-results/SKILL.md): a group's results for a month, without transcripts unless asked.

In Claude, add the skill's folder as a custom skill; in Claude Code, copy it to `.claude/skills/`. Other assistants can read the file as instructions.

## Example prompts

See [examples/prompts.md](examples/prompts.md).

## Licence

The text and skills are under the [MIT licence](LICENSE). The names vis-à-vis and Nordic Emergency Solutions and their logos are not covered by it.

## Contact

Nordic Emergency Solutions ApS, Banegårdsgade 2, 8700 Horsens, Denmark. Security issues: see [security.txt](https://vis-a-vis.nordicemergency.dk/.well-known/security.txt).
