# Update policy

## Daily, automatic (03:00 UTC, .github/workflows/update.yml)
- Refresh AWS releases in updates.json.
- Check the CLF-C02 exam guide version.

## Weekly, by hand
- Check that the workflow runs are green.
- If a new guide version appears, review notes and questions, then change '1.3' in lab.html.

## Rules
- Notes and questions are never changed automatically. Verify against AWS documentation first.
- New releases are news, not exam topics, unless the exam guide lists them.
- No exam dumps. Write original questions only.

## Add a question (append to the end of questions.json)
["Domain","Question",["correct"],["wrong","wrong","wrong"],"Why"]
Append only: saved review history uses the question position.
