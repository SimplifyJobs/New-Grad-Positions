# Contributing to the Job List
Thank you for your interest in contributing to the Coder Quad and Simplify new-grad job list!

Below, you'll find the guidelines for our repository. If you have any questions, please create a [miscellaneous issue](https://github.com/SimplifyJobs/New-Grad-Positions/issues/new/choose).

## Finding a Job to Add
We ask that the jobs openings that you add meet some requirements. Specifically, your posting must
- be in one of the following categories:
    - software/computer engineering
    - computer/data science
    - product management
    - quant
    - any other tech-related field
- be for recently graduated students
- be located in the United States, Canada, or remote.
- not already exist in the list.
- belong to a company using a formal ATS such as Workday, Greenhouse, Ashby, etc.
    - any company using non-ATS platforms such as forms or surveys must be verified/approved on Simplify.

### Check for US new-grad leads locally

If you’re looking for openings to review, this optional Python 3 example checks
the free daily US feed from The [Jobs API](https://thejobsapi.com/). Run it from
the repository root. It needs no key and reads up to 500 jobs. It looks for
graduation language in the posting as well as the title, then skips exact URLs
already in the list, including closed roles.

```python
import json
import re
from urllib.parse import urlencode
from urllib.request import urlopen

with open(".github/scripts/listings.json", encoding="utf-8") as f:
    rows = json.load(f)

seen = {row["url"] for row in rows}
grad = re.compile(r"\b(?:(?:new|recent)[ -](?:college[ -])?grad(?:uate)?s?|graduate program|class of 20\d{2})\b", re.I)
tech = re.compile(r"\b(?:software|data|product|quant|hardware|developer|engineer|analytics)\b", re.I)
params = {"limit": 100}
for _ in range(5):
    url = "https://api.thejobsapi.com/v1/demo/jobs?" + urlencode(params)
    with urlopen(url, timeout=15) as response:
        page = json.load(response)
    for job in page["jobs"]:
        title = job["title"]
        if not tech.search(title) or re.search(r"\b(intern(ship)?|senior|staff|lead)\b", title, re.I):
            continue
        text = title + " " + (job.get("description_text") or "")
        if not grad.search(text) or job["url"] in seen:
            continue
        seen.add(job["url"])
        print(job["organization"], title, job["url"], sep=" | ")
    if not page["next_cursor"]:
        break
    params["cursor"] = page["next_cursor"]
```

A match is only a lead. Check the employer page for an open technical role
that accepts recent graduates. A description can mention a graduate program
without hiring for it. Search the list by company and title too, since the same
role may have several links. If nothing prints, no new links matched that day.
The script does not edit the list or submit issues.

## Adding a Job
Cool! You're ready to add a job to the list. Follow these steps:

1) First create a new issue [here](https://github.com/SimplifyJobs/New-Grad-Positions/issues/new/choose).
2) Select the **New Role** issue template.
3) Fill in the information about your job opening into the form, then hit submit.
> Please make a new submission for each unique position, **even if they are for the same company**.
4) That's it! Once a member of our team has reviewed your submission, it will be automatically added to the `README`

## Editing a Job
To edit a job posting (changing name, setting as inactive, removing, etc.), follow these steps:
1) First copy the url of the job you would like to edit.
> This can be found by right-clicking on the `APPLY` button and selecting **copy link address**
2) Create a new issue [here](https://github.com/SimplifyJobs/New-Grad-Positions/issues/new/choose).
3) Select the **Edit Role** issue template.
4) Fill in the url to the **link** input.
> This is how we ensure your edit affects the correct job posting
5) Leave every other input blank except for whichever fields you would like to update or change about the role.
6) If it is not obvious why you are making these edits, please specify why in the reason box at the bottom of the form.
7) Hit submit. A member of our team will review your revision and approve it shortly.
