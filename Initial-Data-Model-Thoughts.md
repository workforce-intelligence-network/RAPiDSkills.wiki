## Visual schema (most up-to-date)

[https://dbdiagram.io/d/5d7aa7d683427516dc0b9bd6](https://dbdiagram.io/d/5d7aa7d683427516dc0b9bd6)

## Attribute notes + pseudo AR relationships

Occupations
- type (TB, CB, HY)
- rapids_code
- onet_code
- onet_url
- term_length_min
- term_length_max

has_many :industries**
aliases (column?)

OccupationStandard
- type (framework, clone, registered, guidelines)
- organization_id
- creator_id
- occupation_id
- data_trust_approval
- parent_occupation_standard_id
- industry_id
- completed_at
- published_at
- published_by_id (needed?)
- pdf_file 
- excel_file
has_many work_processes
has_many occupation_standard_skills
has_many skills, through: :occupation_standard_skills
has_many registrations (DOL, states, etc.)
has_many subscribers
has_many authors?

OccupationStandardSkill
- belongs_to occupation_standard
- belongs_to skills

Skill
- description
- usage_count ?
- parent_id (if edited from an existing description)
- belongs_to work_process (optional)
- has_many occupation_standard_skills
- has_many occupation_standards, through: occupation_standard_skills
has_many :categories (welding, CNC, etc.. might be the same as work process)

WorkProcess
- title
- description
- hours
- has_many skills

Registration **needs more descriptive name
- occupation_standard_id
- organization_id
- state_id

Organization
- title
- logo
- registers_standards
- type (school, company, unions, government, etc.)

State
- short_name
- long_name
has_many locations
has_many organizations, through locations
has_many registrations

Location


Industry


User
—> with/without account ideally
