---
type: sp
tags: [sp]
---

- CRUD for candidate profile and related sub-entities (education, skills, languages, projects, work experience, social).
- Public methods:
  - `GetProfileAsync(userId: int)` — full profile
  - `GetProfileByCandidateIdAsync(candidateId: int)` — profile by id
  - `UpdateProfileAsync(dto: UpdateCandidateProfileDto, userId: int)` — update main profile
  - `GetVisibilityAsync(userId: int)` / `GetProfileVisibilityAsync(userId: int)` — read visibility
  - `UpdateVisibilityAsync(dto: CandidateVisibilityDto, userId: int)` — change visibility
  - `AddSkillAsync` / `UpdateSkillAsync` / `DeleteSkillAsync` — manage skills
  - `AddEducationAsync` / `UpdateEducationAsync` / `DeleteEducationAsync` — manage education
  - `AddWorkExperienceAsync` / `UpdateWorkExperienceAsync` / `DeleteWorkExperienceAsync` — manage work history
  - `AddProjectAsync` / `UpdateProjectAsync` / `DeleteProjectAsync` — manage projects
  - `AddSocialAsync` / `UpdateSocialAsync` / `DeleteSocialAsync` — manage social links
  - `AddLanguageAsync` / `DeleteLanguageAsync` — manage languages
  - `GetProvincesWithCandidateCountAsync(term)` — province counts
- Tables used: [[Candidate]], [[CandidateEducation]], [[CandidateSkill]], [[CandidateLanguage]], [[CandidateProject]], [[CandidateSocial]], [[CandidateWorkExperience]], [[Skill]], [[Language]], [[Major]], [[Qualification]], [[Prefix]], [[Gender]], [[Nationality]], [[Race]], [[Religion]], [[Province]], [[District]], [[SubDistrict]], [[JobCategory]], [[JobPosition]]
