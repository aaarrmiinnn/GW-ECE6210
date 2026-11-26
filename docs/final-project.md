# Final project

## Overview

Each team completes its group project and submits it through one GitHub repository.
The repository holds your code, your report, and your slides, and links to your recorded presentation.
The final project builds on the idea you shared in the [mid-semester presentation](mid-semester-presentation.md).

- **Team size:** Two students per team
- **Grade:** 18% of the final grade
- **Due:** Friday, December 18, 2026, at 11:59 p.m. Washington, DC time (Saturday, December 19, 8:59 a.m. in Baku)
- **Submit:** Your GitHub repository. Post the repository link on Blackboard, once per team.

There is no live presentation in class.
You record your presentation and put the video link in your repository.

## What to submit

Everything goes in your GitHub repository.

| Item | Requirement | Where it goes |
|---|---|---|
| Code | All project code, with a `README.md` | GitHub repository |
| Report | At most 5 pages as a PDF, or a Jupyter notebook | GitHub repository |
| Slides | The slides from your video, as a PDF | GitHub repository |
| Recorded presentation | 10 minutes or less | Link in the repository `README.md` |
| AI use disclosure | Required if you used AI in any way | In the report and on the last slide |

## 1. Recorded presentation

- Keep the video to 10 minutes or less. We will not grade anything after the 10-minute mark.
- Both team members must present. Split the time about equally.
- Show your slides, plots, or notebook on screen while you talk. Turning on your camera is optional.
- Make sure the audio is clear. Test a short recording first.

### Where to post the video

You can post the video on any online video platform, such as YouTube, Vimeo, Google Drive, or OneDrive.
An unlisted link is fine.
Open the link in a private browser window to make sure it plays without asking for access.

Put the video link at the top of your repository `README.md`.
If you cannot post the video online, send us the file directly and say so in the `README.md`.

### What to cover

1. **Problem:** What engineering problem did you solve, and why does it matter?
2. **Data:** Where does the data come from? How many samples and features are there? Show one plot.
3. **Method:** What models did you use? Include a simple baseline to compare against.
4. **Validation:** How did you split the data, and how did you avoid data leakage?
5. **Results:** Show your main numbers in a table or plot. Compare your model with the baseline.
6. **Computation, memory, or latency:** Report at least one measure, such as model size, number of parameters, or inference time.
7. **Limitations:** What did not work, and what would you try next?

End with a slide that states your AI use. See [AI use disclosure](#4-ai-use-disclosure).

## 2. GitHub repository

- Put all of your project files in one GitHub repository: code, report or notebook, and slides.
- The repository can be public or private.
- If it is private, add the instructor as a collaborator. The GitHub username is `aaarrmiinnn`. Check that the invite was sent before the deadline.
- Add a `README.md` with the team member names, the video link, a short summary of the project, how to get the data, how to install the dependencies, and how to run the code.
- List the dependencies in a file such as `requirements.txt`.
- Every number and plot in your report must come from the code in the repository.
- Do not upload large datasets. Give a link and a short download step instead.
- If you use code from another source, say where it came from in a comment or in the README.
- We grade the last commit made before the deadline.

## 3. Report

Submit **one** of the two formats below.

### Option A: Written report

- At most 5 pages, as one PDF file in your repository
- Use a font size of at least 11 points
- References and the AI use disclosure do not count toward the 5 pages
- Name the file `ECE6210_Final_<LastNames>.pdf`, using the last names of both team members

### Option B: Jupyter notebook

- Use one main notebook in your repository in place of the written report
- Explain each step in Markdown cells, not only in code comments
- Run the whole notebook from top to bottom before you submit, and save it with the outputs shown
- Keep it focused. A reader should be able to follow it in about the same time as a 5-page report

### What the report should include

Both formats should cover the same parts:

1. Problem statement and why it matters
2. Data: source, size, features, and any cleaning
3. Methods, including the baseline
4. Validation procedure
5. Results, with tables or plots and a comparison with the baseline
6. Computation, memory, or latency analysis
7. Limitations and next steps
8. Contributions: one or two sentences on what each team member did
9. References
10. AI use disclosure

## 4. AI use disclosure

If you used an AI tool in any way, you must disclose it.
This includes writing or fixing code, writing or editing text, making slides, preparing the video, and finding ideas.

The disclosure must:

- Name each tool
- Say what you used it for
- Say which parts of the project it affected

Put the disclosure at the end of the report or notebook and on the last slide of the video.
If you did not use any AI tool, write "No AI tools were used."

See the AI use policy in the [course README](../README.md#use-of-ai-tools).

## Grading

The project is graded on the quality of your work and how clearly you present it.
We look at:

- How clear and well chosen the engineering problem is
- Whether the data, method, and validation fit the problem
- Whether the results are correct, backed by your code, and compared with a baseline
- The quality of the analysis, including computation, memory, or latency
- How clear the report and the video are
- Whether the code runs and is easy to follow

### Low-quality AI output

Using AI is allowed, but you are responsible for everything you submit.
We reserve the right to take off points for low-quality AI output, even if you disclosed it.
Examples include generic text that does not say anything specific about your project, claims that your results do not support, code that you cannot explain, and made-up references.
We may ask any team to explain its code or results.

## Late work

A maximum extension of two days may be used for a project deliverable unless a different arrangement is approved.
See the [syllabus](syllabus.md#attendance-and-late-work).

## Submission checklist

Your GitHub repository contains:

- [ ] All project code and a `requirements.txt` or similar file
- [ ] The report PDF, or the notebook run with outputs saved
- [ ] The slides as a PDF
- [ ] A `README.md` with team member names, the video link, and steps to run the code
- [ ] AI use disclosure in the report or notebook and on the last slide

Before the deadline:

- [ ] The video link plays without asking for access
- [ ] The instructor (`aaarrmiinnn`) has access if the repository is private
- [ ] The repository link is posted on Blackboard, once per team
