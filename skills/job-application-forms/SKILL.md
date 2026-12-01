# Job Application Forms

## Draft from confirmed facts only

- Use only facts the user confirmed or a source you checked.

- Leave out unverified items, and never present uncertainty as fact.

- Take titles, dates, employers and education from the resume.

- Put leadership work in the duties description, not in the standing title.

- Leave out any experience the user said must not appear.

## Lead with the story the hiring manager can explain

- Open with what the user wants to do in the role and why the fit is clear.

- Keep the opening short enough to repeat to a manager above.

- Follow it with evidence from confirmed work, and cut the rest.

- Record language ability as the user states it, and never upgrade it.

## Check the employer's rules before you write

- Read the employer guidance on AI use before you draft any essay or cover text.

- Ask the user to write the first draft when the guidance allows only polishing or translation.

- Polish or translate only the draft the user wrote, and never generate the answer for them.

- Ask the user about a required question you do not know, and leave it unanswered rather than guessing.

## Verify the role and show the draft for review

- Verify the deadline, location, language and work pattern on the official page.

- Ask the user for the start date and any relocation condition, and never invent either one.

- Present the completed form and every supporting document for review, and wait for approval before you submit.

- For a submission you cannot edit after sending, accept only an explicit sign-off that names the draft or its contents.

- Do not treat a short acknowledgement such as OK as approval for a one-shot submission, and ask the user to confirm the exact text first.

- Treat the appeal sheet as required in every application, not as an optional extra.

- Check the attachment size cap on each form, and use the compressed appeal sheet when the original would exceed the cap.

- When a form has no slot for the appeal sheet, ask the agent for a submission route, and send it by email only with approval.

- When a site rejects cloud-browser login with a generic error, do not retry it, and use the user's own browser on Secretary-PC through the CDP Edge instead.

- Re-establish the SSH forward to the CDP Edge after a virtual machine restart, and confirm the browser responds first.

- The launcher passes tab-freezing disable flags, and if an upload still stalls, set the CDP tab lifecycle state to active and verify it by server-issued ids.

- Keep the submitted record with the employer name, the role, the date and any reference number returned.

## Edit the resume only in native Excel

- Never open and save the resume Excel template with a programmatic editor, because that round trip breaks its layout.

- Edit the template in Microsoft Excel on Secretary-PC through Excel COM over SSH, and export the PDF from that same session.

- Strip chat formatting from any text you copy into a document, and read the finished file back before you export it.

- Check the exported PDF for layout and stray formatting before you send it.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading employer mail about selection status.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing the resume and cover letter.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding and saving application files.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md).

## Alternatives for better results

- Offer a short tailored cover note when a long document would bury the fit.

- Ask the user to write the personal essay in their own words when the guidance restricts AI drafting, and help only with polish after that draft exists.

- Reuse the confirmed resume as the single source for titles and dates, and ask the user when a form asks for something it does not cover.
