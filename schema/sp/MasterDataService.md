---
type: sp
tags: [sp]
---

- Cached master data (job types, groups, categories, work modes, geo).
- Public methods:
  - `GetJobTypesAsync()` — job types
  - `GetJobGroupsAsync()` — job groups
  - `GetJobCategoriesAsync()` — job categories
  - `GetWorkModesAsync()` — work modes
  - `GetProvincesAsync()` / `GetProvinceByIdAsync(id)` — provinces
  - `GetDistrictsAsync(provinceId)` / `GetDistrictByIdAsync(id)` — districts
  - `GetSubDistrictsAsync(districtId)` / `GetSubDistrictByIdAsync(id)` — sub-districts
  - `InvalidateJobTypes()` / `InvalidateJobCategories()` / `InvalidateJobGroups()` / `InvalidateWorkModes()` / `InvalidateLocations()` — cache busters
- Tables used: [[JobType]], [[JobGroup]], [[JobCategory]], [[WorkMode]], [[Province]], [[District]], [[SubDistrict]]
