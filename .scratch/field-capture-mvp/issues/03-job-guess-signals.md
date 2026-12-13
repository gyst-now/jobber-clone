# What signals the Job guess can use

Type: research
Status: resolved
Blocked by: 

## Question

On Android, which signals can drive a Job guess and how good are they: GPS/fused location accuracy on a job site, geofencing, Wi-Fi/cell hints, time of day? What are the battery costs and background-execution limits? How do comparable apps pick the job automatically?

## Answer

Make the Job guess at capture time, with the app in the foreground. Take one high-accuracy location fix (usually within about 50 m with GPS, but it can be hundreds of metres or worse on network-only fixes in rural areas). Rank Jobs by distance, allowing for the fix's accuracy, and narrow the list to the Operator's assigned Jobs for today where the Job source has them. With no fix, fall back to the most recent Job. This needs no background location permission, so Android's background limits and Play's background-location review mostly don't apply. Geofencing (100–150 m minimum radius, minutes of latency, "Allow all the time" permission) and raw Wi-Fi or cell scans add little and cost a lot, so they're out of the MVP. Geofencing could come back later for an "arrived at Job" prompt. CompanyCam (a list of nearby projects) and Jobber (about 200 m geofences, asking when several visits share a site) both still have a person confirm, as our banner does.

Open risk: from 2027-01-27, Play may require Android 17's location button for one-time location use in apps targeting API 37. Check this before picking a target SDK.

Findings: branch `research/job-guess-signals`, `.scratch/field-capture-mvp/research/job-guess-signals.md` (commit a7aa545).
