---
type: sp
tags: [sp]
---

- Company CRUD, landing page config, suggestions, verification.
- Public methods:
  - `GetCompaniesAsync(pagination)` — paged list
  - `GetCompaniesGridAsync(filter: CompanyFilter)` — paged grid view
  - `GetCompanySuggestionsAsync(term: string)` — autocomplete
  - `GetProvincesWithCompanyCountAsync(term)` — province counts
  - `GetCompanyAsync(id: int)` — detail
  - `GetCompanyViewAsync(id: int)` — public view
  - `CreateCompanyAsync(dto: CreateCompanyDto, userId: int)` — create
  - `UpdateCompanyAsync(id: int, dto: UpdateCompanyDto, userId: int)` — update
  - `DeleteCompanyAsync(id: int, userId: int)` — soft delete
  - `GetMyCompaniesAsync(userId: int)` — companies for current employer
  - `GetLandingPageConfigAsync(companyId: int)` / `UpdateLandingPageConfigAsync(...)` — landing page config
  - `CheckSlugAvailabilityAsync(slug: string, excludeCompanyId: int?)` — slug uniqueness
  - `GetPublicLandingPageAsync(slug: string)` — public landing page
- Tables used: [[Company]], [[CompanyRole]], [[EmployerCompany]], [[Employer]], [[JobGroup]], [[JobType]], [[Role]], [[Province]], [[District]], [[SubDistrict]]
