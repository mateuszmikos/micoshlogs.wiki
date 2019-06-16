This is simple usage of MicoshLogs.

# Usage

## Construct

Constructor of MicoshLogs accepts two parameters, second is optional.
```
$logs = new MicoshLogs($param1, $param2);
```

$param1 is a name for dir with logs. When you put something like:
```
'test'
or 'xyz'
or simply 'mylogs/logs/betterthanother/another'
```
you will find your logs:
```
www/
|-test/
|--log_2019_06_16.txt
|--log 2019_06_17.txt
|-xyz/
|--log_2019_06_16.txt
|-mylogs/
|--logs/
|---betterthanother/
|----another/
|-----log_2019_06_16.txt
```

$param2 is a additional prefix for log name, for example code:
```
$logs = new MicoshLogs('myLogs', 'CRON');
```
Will generate:
```
www/
|-myLogs/
|--CRON_log_2019_06_16.txt
|--CRON_log_2019_06_17.txt
```

## l() or saveToLog()

I think what most time You will use shorthand method ->l(), but You must know what $logs->l(); and $logs->saveToLog(); are equal.

So, what exaclly l() and saveToLog() doing?

Writting a "line" to log file. Let's see some examples!

If You code something like:
```
$log->l('This is my first log');
```
When in Your log You will see:
```
[2019-06-16 00:24:40] This is my first log
```

You can even add second parameter to achieve something like this:
```
$log->l('Starting fight with code', 'Info');
// Some code here...
if (!$ok)
{
    $error = 'Something went wrong.';
    $log->l("No errors. Kappa...\n\n$error\n", 'Error');
} else {
    $log->l('Nailed it!', 'Success');
}
$log->l('Script ended.', 'System');
```
If You are lucky and everything is ok in log file You will find:
```
[2019-06-16 01:01:02] [Info] Starting fight with code...
[2019-06-16 01:03:23] [Success] Nailed it!
[2019-06-16 01:03:24] [System] Script ended.
```
or if You don't:
```
[2019-06-16 01:01:02] [Info] Starting fight with code...
[2019-06-16 01:03:23] [Error] No errors. Kappa...

Something went wrong.

[2019-06-16 01:03:23] [System] Script ended.
```


### Other example

Let's think about our Cron. It's working, but not always. Log it!
By the way, let's also check the import script separately. Separated logs, one directory :).

```
$cronLogs = MicoshLogs('logs', 'cron');
$importLogs = MicoshLogs('logs', 'import');
$cronLogs->l('Starting Cron wild actions.', 'System');
// Some cron's code here

if ($needImport)
{
    $cronLogs->l('Need reimport, starting.', 'Notice');
    $importLogs->('Starting import from Cron.', 'System');
    // Some import magic
    if (count($errors) == 0) $importLogs->l("Image (#$lastSavedImage) imported correctly!", 'RareSuccess');
    else {
        $imageWithProblem = $lastSavedImage + 1;
        $importLogs->l("There was a problem saving the image #$imageWithProblem.", 'Error');
    }
    // Some other code
    $importLogs->l('Import completed.', 'System');
}

if (count($errors) > 0) {
    $cronLogs->l('One or more errors appeared in import log.', 'Warning');
}

// Some cron's code
$cronLogs->l('Cron work completed.', 'System');
```

And now, our output will be simple and easy to read!
```
logs/
|-cron_log_2019_06_16.txt
|-import_log_2019_06_16.txt
```
In first file we will find:
```
[2019-06-16 22:22:22] [System] Starting Cron wild actions.
[2019-06-16 22:23:31] [Notice] Need reimport, starting.
[2019-06-16 23:10:04] [System] Cron work completed.
```
or:
```
[2019-06-16 22:22:22] [System] Starting Cron wild actions.
[2019-06-16 22:23:31] [Notice] Need reimport, starting.
[2019-06-16 22:59:01] [Warning] One or more errors appeared in import log.
[2019-06-16 22:59:04] [System] Cron work completed.
```
And in second file we will find something like:
```
[2019-06-16 22:23:31] [System] Starting import from Cron.
[2019-06-16 22:24:00] [RareSuccess] Image (#1) imported correctly!
[2019-06-16 22:24:13] [RareSuccess] Image (#2) imported correctly!
...
[2019-06-16 23:00:27] [RareSuccess] Image (#3600) imported correctly!
[2019-06-16 23:01:01] [RareSuccess] Image (#3601) imported correctly!
[2019-06-16 23:01:01] [System] Import completed.
```
or like:
```
[2019-06-16 22:23:31] [System] Starting import from Cron.
[2019-06-16 22:24:00] [RareSuccess] Image (#1) imported correctly!
[2019-06-16 22:24:13] [Error] There was a problem saving the image #2.
...
[2019-06-16 22:52:52] [Error] There was a problem saving the image #3599.
[2019-06-16 22:53:30] [RareSuccess] Image (#3600) imported correctly!
[2019-06-16 22:55:59] [RareSuccess] Image (#3601) imported correctly!
[2019-06-16 22:59:00] [System] Import completed.
```