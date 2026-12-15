# Week-1-Report-Intern-3-Data-Engineering-and-Integration
Week 1 of the Swatcloud College Outreach Analytics Internship. 
This project documents the source data inventory, identifies key entities and data granularity, and establishes the foundation for database design, shared IDs, data integration, and quality control across U.S. and Canadian institutions.
This week my task was to design the shared data model that the rest of the team will load data into and build on. The specification asked me for an entity relationship diagram, shared IDs, source metadata and record-grain rules. This report explains how I approached the design, presents the diagram, and sets out the IDs, metadata and rules I defined.
I based the model on the synthetic starter data Swatcloud College provided: nine CSV files and a README. All records in those files are fictional, so I treated them as practice data and not as market estimates.
2.Design approach
I started from how the data will be used. The team needs to count institutions and campuses correctly, roll enrollment up by city and region, and keep evidence and outreach data traceable and safe to use for modelling. With that in mind, I followed seven principles for every table and rule:
1.I kept institutions and campuses in separate tables. That way an institution is counted once at each level of reporting, however many campuses it has.
2.I made every record traceable to its source. Each loaded row carries a source_id and a batch_id, linking it to the source register and to the load run that wrote it.
3.I store what the source reports, at the level it reports it. Blanks stay blank and are labelled. Nothing is imputed or spread across campuses or cities.
4.I kept measures distinct. Annual and fall headcount, completions and full-time equivalents are separate measures, and none stands in for another.
5.I chose stable, shared keys. I kept the starter files' own IDs as the keys so the whole team can reference the same records easily. External IDs from production sources (for example IPEDS UnitID) will be linked through a crosswalk table rather than replacing them.
6.I designed against data leakage. Split labels are stored apart from model features, and features use only data available at their as-of date.
7.I made sure nothing is dropped silently. Excluded, orphan or conflicting records are logged and counted on every load.
