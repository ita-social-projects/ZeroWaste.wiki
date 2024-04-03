# General Workflow
1. QC or Developer creates User Story from Repository Issues, without adding it directly to the Project Board. [More about the issue structure](https://github.com/ita-social-projects/ZeroWaste/wiki/Issue-structure)
2. The team and Tech Expert must then consider the issue, then move to “Backlog” or close with a comment.
3. The Developer can assign themselves to the Issue from the “Backlog”, move it to the “In Progress” and start working on it.
4. After the Developer resolves the issue, they open a Pull Request to the Develop branch. [More about Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

**Do not forget to set base:main to base:develop before creating PR.**

![image](https://github.com/ita-social-projects/ZeroWaste/assets/64698588/6af2b606-38f1-4a9e-b00d-8092fd1a4988)

5. The developer should assign themselves to this Pull Request and link it to any relevant User Stories and Dev Tasks. Once completed, the linked issues on the Project board must be moved from "In Progress" to "Ready for Review."

<p align="center">
<img width="235" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/3535617d-35d5-4e36-b864-40b828ab835c">
</p>

6. The Pull Request must pass all automated checks and be peer-reviewed and approved by at least one team member and the Tech Expert.

<p align="center">
<img width="537" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/b092935e-f9f2-4a4c-a7f1-6c626b9eb919">
<img width="231" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/112e3d71-9d3d-4399-9ddf-82190f5b55d2">
</p>

7. After receiving two approving reviews (from a team member and the Tech Expert) and resolving possible Merge Conflicts, the Developer can Merge the working branch to the Develop branch, then delete the current branch.
 [More about Merge Conflicts](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts)

<p align="center">
<img width="687" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/d352681a-423b-47be-8ee3-32b8c4d1b431">
</p>

8. After a successful merge, the linked User Story (Dev Task) must be moved from "Ready for Review" to "Ready for QA". If the quality control team (QC) detects any insufficiency in the bug fix or new functionality to meet the requirements, the QC and developer must work together to resolve the differences.In order to do this, QC team member assings 'Rejected by QC' label to the issue and leaves comment what`s wrong in it. After that  labeled issue must be moved from "Ready to QA" to "Rejected" on the Project board. Developer move rejected issue to "In Progress" and start resolving problem. Steps 4-7 of General Workflow are repeated and issue return to "Ready for QA" for confirmation testing by QC team and validation.

9. User Story (Dev Task, Bug Report) which has passed the test execution and has closed like compleated by QC team member moves to "Ready to Deploy" automatically.

# Creating an Issue
* QC or Developer can create a new issue from Milestone. [More about the issue structure](https://github.com/ita-social-projects/ZeroWaste/wiki/Issue-structure)
User Story can be as small as needed, if the functionality described is too big, consider creating [Epic](https://www.atlassian.com/agile/project-management/epics) and then dividing it into smaller User Stories.
In the User Story template, there is a Tasks subsection, so you can split the story into smaller pieces if needed.

<p align="center">
<img width="847" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/1a5d307b-7e80-4904-a435-0507e49d89cb">
</p>

* The Tasks can be converted to a separate issue, so when you create a Pull Request you should link it both to the User Story and Task issue.


<p align="center">
<img width="846" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/6a6676d1-b3ad-4e6c-8e36-9ba0f1b02705">
</p>

* It is recommended to use the Dev Task Label for such issues.

<p align="center">
<img width="278" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/b8b540e5-6a21-4c0c-9df7-9896064c2110">
</p>

* Also, if under the current Issue or PR, there is a comment/suggestion that requires creating a separate issue/PR to resolve it, you can select Reference in a new issue.

<p align="center">
<img width="644" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/14a709b3-46ac-4e16-b164-d9b4e15bb94e">
</p>

* This will create an issue with the comment reference. Create a descriptive title and add a detailed description to the Body.

<p align="center">
<img width="541" alt="image" src="https://github.com/ita-social-projects/ZeroWaste/assets/64698588/ab8ed6f3-70e8-493f-9617-e09e51ed0904">
</p>

# Creating an Issue by QC
QC has to create a new issue from Milestone. More about Milestones please find [here](https://github.com/ita-social-projects/ZeroWaste/wiki/Issue-structure)

**Step 1**. Choose appropriate Milestone from the list of Milestones

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/a542ae52-6025-4916-98f1-5cd6476b7a1f)

**Step 2**. Click ‘New Issue’ button

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/2463a006-fa1f-45b8-b509-587a60207d42)

**Step 3**. Choose ‘Bug report’ -> ‘Get started’ button

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/abdcde19-73cb-4eff-b5b2-1ac9793f2bd8)

**Step 4**. QC creates new issue without adding it directly to the Project Board and without assignee. Developer can assign themselves to the Issue from the “Backlog”, move it to the “In Progress” and start working on it. 
All the necessary information should be filled in the Bug report:

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/46f3e3e8-734e-4ffd-925c-7b35d30784ea)

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/c46836d1-b075-4e7e-9b9e-0a022b3246f6)

**Step 5**. Paste any additional information (video or photo) in order to describe current issue in more detail

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/eb740afc-3ff3-44ad-8ec4-1fdfc9a1b829)

**Step 6**. Click ‘Submit new issue’ button

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/02e36a81-80d4-452a-99b9-02f326354da8)

Please see an example

![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/f8f13095-465d-4a6d-9ab3-fcd026941c1a)

In case there are any issues that are related to newly created issue please note this information in the comment and link it to any relevant issue:
****
![image](https://github.com/ita-social-projects/ZeroWaste/assets/145603083/7624f589-9ff1-4f80-a322-beb32ed1def7)


