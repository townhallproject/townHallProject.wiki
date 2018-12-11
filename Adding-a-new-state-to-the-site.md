### FRONT END
1. To make sure routing works in `firebase.json` add to 
 ```
"rewrites": [
       {
         "source": "/[STATE_NAME}",
         "destination": "/index.html"
       },
```
Add variations of the name.

Time: 10mins

2. Add logo for the state in Images/[STATE_ABR]:

* `THP_logo_inverse.png`

* `state-icon.png`

Time: 1 hour 

3. Add link to dropdown menu 
```<a href="/[STATE_NAME.toLowerCase()]" class="stateNav-[STATE_NAME]">[STATE_NAME]</a>```
    Time: < 30 mins

### DATABASE
1. Add state legislatures to `state_legislators_data/[STATE_ABR]` and `state_legislators_data_ids/[STATE_ABR]` for new state.
Time: requires spreadsheet of the state legislators. 

Time: 30min - 2 hours

### SUBMISSION FORM
1. Add state tab for entering events 
