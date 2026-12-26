# Career Garden

Private opportunity management dashboard, independent of ChatGPT.

## Workspaces
1. Summer 2027 internships (including summer-to-fall): applications, recruiters, email and LinkedIn outreach. Prioritize Handshake and LinkedIn sources.
2. Research and graduate applications: summer research, PhD applications, professors tagged summer research / PhD / both, lab interest forms.
3. Fellowships, programs and communities: https://aspaceforeveryone.netlify.app/ and https://github.com/Jose-Gael-Cruz-Lopez/underclassmen-opportunities.

## Requirements
Import existing Internship Tracker, Summer Research Tracker and PhD To-Do while preserving application history. Record source URL, application URL, deadline, eligibility, status, contact and follow-up. Support adding and editing records, separate outreach completion, filtering and deduplication. No general personal to-do list.

## Proposed architecture
Private repository for source code; authenticated web application with private Google Sheets as canonical data storage. No personal records or credentials in public assets. Google account access must be restricted to the owner. Website and connected sheet changes should synchronize; Excel and Docs imports/exports are separate from live sync.

## Implementation status
Requirements only. Website, hosting, authentication, tracker imports and synchronization are not yet implemented or tested.
