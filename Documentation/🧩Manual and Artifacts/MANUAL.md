# Operator manual: DATATYPE.wireless.SOUNDbase

## Purpose

The worker reads a SoundBase CSV export. It finds each column by its header name. It returns one record for each row that carries a usable frequency.

The worker has no screen of its own. It takes jobs from the message bus and answers on the message bus. The panel that shows the table is in the Data Migration tab of APK.audio.

![Output of read-only commands in this repository](../📸Shots/DATATYPE.wireless.SOUNDbase-output.png)

Figure 1. Real output of read-only commands run in this repository: the configuration, the files and the header line of a fixture.

## Before you start

- You need a SoundBase CSV export.
- The file must be 8 MiB or smaller.
- The broker and the worker containers must run.
- Make sure that the export has a `Frequency` column.

## Start the worker

1. Set the variable `APK_DEPS_TOKEN` for the image build.
2. Run `docker compose -f PODS/POD.workers/Docker/docker-compose.yml up -d --build wireless-soundbase` from the APK.audio root.
3. Check that the container `Worker-WIRELESS_SOUNDBASE` is healthy.

The worker opens no network port. Its only door is the bus.

## Import a file in the panel

1. Open the Data Migration tab.
2. Open the frame for this format.
3. Press the button **LOOK FOR SOUNDBASE FILE (.csv / .pdf)...**.
4. Select the file.
5. Wait for the table to fill.

The browser reads the file and sends its content as a job. The panel sends no file path. The table shows these columns: name, group, model, band, frequency_mhz, spacing.

## Columns the worker reads

The worker reads the header row by name. It accepts `group`, `model`, `band`, `name`, `preset`, `spacing` and `frequency`. The column order is free. A missing column gives an empty field.

## Import a file from the bus

1. Subscribe to `APK.audio/System/Protocols/wireless_soundbase/incoming/result`.
2. Build a job with a `job_id`, a `filename` and either `text` or `content_b64`.
3. Publish the job to `APK.audio/System/Protocols/wireless_soundbase/outgoing/job`. Do not set the retain flag.
4. Wait for the answer with the same `job_id`.
5. Read `ok` first. When `ok` is false, read `error`.

The answer is not retained. A client that subscribes late does not get it.

## See the imported carriers

The worker keeps the carriers of each imported file until you import a file with the same name again. It also keeps them until it restarts. Each carrier appears on the bus under `APK.audio/System/Protocols/wireless_soundbase/Device/`. A carrier has the status `discovered`. That means that a plan names it. It does not mean that a transmitter answered.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No answer arrives. | The worker container is not running, or the broker is down. | Start the broker and the worker. |
| The answer says the job has no job_id. | The job has no `job_id` string. | Add a `job_id`. |
| The answer says the job carries neither text nor content_b64. | The file content is missing. | Add the content. |
| The answer says the file is too large. | The file is larger than 8 MiB. | Split the file. |
| `status` is `empty`. | No row has a usable frequency. | Check the file and `skipped_rows`. |
| A second job gets a busy answer. | One job runs at a time. | Send it again later. |
| The answer says there is no Frequency column. | The header row has no column named `Frequency`, `Frequency (MHz)`, `Freq`, `Freq (MHz)` or `MHz`. | Export the report again with a frequency column. |

## Limits

- Usable frequencies are above 100 MHz and below 3000 MHz.
- The worker reads CSV only. Send a PDF report to the `wireless_pdf` worker.
- The panel table shows six of the seven fields. It does not show `preset`.
