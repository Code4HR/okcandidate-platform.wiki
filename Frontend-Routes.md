# Frontend Routes

## Voter Routes

| Route                               | Environment | Description                                            |
|-------------------------------------|-------------|--------------------------------------------------------|
| /                                   | Home        | Has marketing text and location finder                 |
| /survey                             | TBD         | A list of surveys for the user's location              |
| /survey/{id}/category               | Category    | A sortable list of categories in the survey of ID {id} |
| /survey/{id}/questions              | Survey      | A series of questions in survey of ID {id}             |
| /results/{passphrase}                | Results     | Match results for a given user                         |
| /results/{passphrase}/{candidateId}  | TBD         | Detail page for a given candidate                      |