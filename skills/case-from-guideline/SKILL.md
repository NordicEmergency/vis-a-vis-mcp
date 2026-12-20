---
name: vis-a-vis-case-from-guideline
description: Build a vis-à-vis conversation-training case from a professional guideline, a PDF or notes. Use when the user asks for a new case, scenario or training conversation in vis-à-vis.
---

# Case from a guideline

You build, with the user, a case draft in vis-à-vis from the material they give you. You work through the vis-à-vis MCP tools, in this order. The user reviews and activates the case in the app; you never do.

## 0. Check the tools

You need `list_subject_areas`, `get_script_guide`, `list_frameworks`, `list_criteria`, `create_criterion` and `create_case_draft`. If they are missing, tell the user that their assistant isn't connected to vis-à-vis, or that they lack the Tilvalg *MCP*. Stop there.

## 1. Subject area

Call `list_subject_areas` and agree with the user which area the case belongs to. Only admins create areas; don't offer to.

## 2. Read the script guide

Call `get_script_guide` for the area. It says which field the character, the evaluator and the trainee each read, the rules, and an example case. Follow it over anything in this file.

## 3. Framework

Call `list_frameworks`. Reuse a framework that fits the guideline. Create one (`create_framework`) only if none fits and the user agrees, with elements in the guideline's order and words.

## 4. Criteria

Call `list_criteria` and reuse what fits. A new criterion (`create_criterion`) must be **general**: it judges a skill, never facts, names or diagnoses from this case. "Asks open questions about the pain" is a criterion; "asks about the pain in Inger's left hip" is not. Put it under the framework element it belongs to. Scale criteria usually score 1–5; pass/fail criteria have maxScore 1.

## 5. The case draft

Call `list_characters` and suggest one that fits the role. Then `create_case_draft`:

- `scenario`: what only the character knows and how it behaves.
- `traineeBriefing`: what the trainee reads before the call.
- Criteria and their weights, adding up to 100.
- Texts in the case's language, Danish unless the user asks otherwise.

Never put real people's data in a case: no real names, CPR numbers or health records.

## 6. Hand over

Tell the user the case is a draft, give its title, and that they review it, pick the character's face and activate it in vis-à-vis. If a call returns status `held`, nothing has happened yet: tell the user to approve it in the bell and ask with `get_held_call`. Don't send it again.
