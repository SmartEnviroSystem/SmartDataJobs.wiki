Jobs can be chained. If one job ends the result can checked and a following job can be started depending on the result. Chaining is configured in datajobs_chain table.


|Parameter        |Description                                               |Default       |optional|
|-----------------|----------------------------------------------------------|--------------|--------|
|pre_job_id       |Id of the previous running job                            |-             |no      |
|post_job_id      |Id of the job that should be started                      |-             |no      |
|checkkey         |Key to search in the (json) result of previous job        |-             |yes     |
|checkvalue       |Expected value needed to start the post job               |-             |yes     |
|checkchanged     |Key to check if it has changed from last result. Run post job only on change.|- |yes  |
|active           |If false the chain is stopped at this point               |true          |yes      |
