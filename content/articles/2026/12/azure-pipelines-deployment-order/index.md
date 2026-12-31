---
title: "Which Azure Pipelines deployment finished last?"
description: "Use PowerShell 7 to find the last successful deployment after a rollback and spot a newer failed attempt."
author: Steven Ryssaert
authors:
  - Steven Ryssaert
date: "2026-12-17T00:00:00+00:00"
categories:
  - DevOps
tags:
  - Azure Pipelines
  - deployment history
  - Sort-Object
---

Run 212 shipped a change. Ten minutes later someone rolled back by rerunning the deployment stage of run 209. Then run 213 failed.

Which run would you put in the handover? If you pick the highest successful run number, you get 212. That misses the rollback. If you only mention 209, the next person misses the failure.

## Try it in PowerShell 7

These are made-up records for one pipeline, stage and deployment job targeting a single Azure DevOps Environment. The rows are deliberately out of order. You can paste the examples into one session without installing a module or signing in.

```powershell
$history = @'
Run,Result,Finished
213,failed,2026-12-01T10:20:00Z
212,succeeded,2026-12-01T11:00:00+01:00
214,inProgress,
209,succeeded,2026-12-01T10:10:00Z
'@ | ConvertFrom-Csv
```

Try sorting the finish times as text. The 11 o'clock entry looks like the latest success. It's actually 10:00 UTC, ten minutes before the rollback.

## Sort by the instant each job finished

The function below takes the rows as a collection. It skips unfinished jobs, converts each timestamp to UTC and sorts once. It returns objects so you can use the result in another command.

```powershell
function Get-DeploymentHandover {
    param([Parameter(Mandatory)][object[]]$Records)

    $finished = foreach ($row in $Records) {
        if (-not $row.Finished) { continue }
        $time = [datetimeoffset]::ParseExact(
            $row.Finished, 'yyyy-MM-ddTHH:mm:ssK',
            [cultureinfo]::InvariantCulture
        )
        [pscustomobject]@{
            Run = $row.Run
            Result = $row.Result
            FinishedUtc = $time.UtcDateTime
        }
    }

    $ordered = $finished | Sort-Object FinishedUtc -Descending
    $successes = $ordered | Where-Object Result -eq 'succeeded'
    foreach ($set in 'LastFinished', 'LastSuccess') {
        $rows = if ($set -eq 'LastFinished') { $ordered } else { $successes }
        $first = $rows | Select-Object -First 1
        if (-not $first) { continue }
        $rows | Where-Object FinishedUtc -eq $first.FinishedUtc |
            ForEach-Object {
                [pscustomobject]@{
                    Check = $set
                    Run = $_.Run
                    Result = $_.Result
                    FinishedUtc = $_.FinishedUtc
                }
            }
    }
}

Get-DeploymentHandover -Records $history
```

| Check | Run | Result | FinishedUtc |
|---|---|---|---|
| LastFinished | 213 | failed | 10:20 |
| LastSuccess | 209 | succeeded | 10:10 |

I'd hand over "209 rolled back successfully. Check what 213 changed before it failed. 214 is still running."

A failed job can change part of a service. Check the running version before telling anyone what's live.

## What if two jobs finish at the same time?

Add another success with the same finish time as the rollback, expressed in a different time zone.

```powershell
$extra = [pscustomobject]@{
    Run = '215'
    Result = 'succeeded'
    Finished = '2026-12-01T11:10:00+01:00'
}
Get-DeploymentHandover -Records ($history + $extra) |
    Where-Object Check -eq 'LastSuccess'
```

You get both 209 and 215. The timestamps can't settle the order. Open both runs and check the deployment steps. If there's no success in the records you supplied, you won't get a LastSuccess row.

## Check one release with a teammate

In Azure DevOps Services, open **Pipelines > Environments**, choose an environment and open **Deployments**. Pick one YAML deployment job and compare its latest finished attempt with its latest success. Can you both explain any difference?

The CSV is a teaching example. It expects whole seconds with an offset or Z. If you're adapting it to [Azure DevOps deployment records](https://learn.microsoft.com/en-us/rest/api/azure/devops/environments/environmentdeploymentrecords/list?view=azure-devops-rest-7.2), account for fractional seconds and check how much history you retrieved. Keep different pipelines, stages and jobs separate.

I build Worre. I put a [second PowerShell exercise](https://github.com/binair-io/worre-packages/blob/main/stage-history.md) in its repo for the case where two jobs share a stage and only one succeeds. You can run that example offline too.
