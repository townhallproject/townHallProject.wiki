1. Convert local time to timestamp with offset 

`moment(th.dateObj).tz(tzString).format()`
// example output: 2019-10-07T17:30:00-04:00

2. Convert to local time if you know the zone name
`event.zoneName = 'America/New_York'`
`moment(event.timeStart).tz(event.zoneName).format('MMMM Do YYYY, h:mm a z')`

3. Convert to local time from date time stamp with offset
`moment.parseZone(record.timeStart).format('ddd, MMM D YYYY h:mm a z');`