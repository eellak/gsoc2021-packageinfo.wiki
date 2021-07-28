### Weeks 1-2 (June 7 - June 21)

- Started working on the front-end / initialized React project
- Converted provided sample data-set from CSV format to JSON
- Studied [react-data-table component documentation](https://github.com/jbetancur/react-data-table-component#readme)
- Implemented first working front-end version and created corresponding [*Pull Request*](https://github.com/eellak/gsoc2021-packageinfo/pull/2#issue-673898190)

### Weeks 3-4 (June 22 - July 5)

Added functionality in front-end:
- URL query parameters, so that searching results can reproduced via links
- Export selected (or all) packages to CSV, JSON format options
- Select the data table's columns to be presented options
- React performance improvements by programmatically preventing unnecessary re-renders

### Week 5 (July 6 - July 12)
- Implemented a python script for collecting apt packages' info
- Exported all Ubuntu packages' info to JSON file
- Added Dockerfile for Ubuntu packages

### Week 6 (July 13 - July 19)
- Made improvements to the package collector script (added parallel processing for faster execution)
- Exported all Ubuntu packages' info to new JSON file (SWHIDs now included)
- Added extra Dockerfiles for Debian, Fedora distributions

### Week 7 (July 20 - July 26)
- Starting implementing the backend (Django)
- Implementing the db's schema via Django models
- Implementing API endpoints for db querying