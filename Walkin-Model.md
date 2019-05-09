# Walkin Model

Model for walkins for the "Walkins" page.

| Field | Description | Type | Max Length| 
| --- | --- | --- | --- |
| user_id | The ID of the user requesting the walk-in | ForeignKey | n/a |
| advisor_id | The ID of the advisor that the user requested | ForeignKey | n/a |
| order | The user's place in line | IntegerField | n/a |
| comments | Comments from the user left for the advisor | TextField | n/a |