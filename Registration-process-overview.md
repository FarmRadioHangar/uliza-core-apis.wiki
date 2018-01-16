This is a technical overview of the Uliza registration process. 

![](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docs/assets/g3549.png)

#### Prerequisites

The following [environment variables](https://www.networkworld.com/article/3215965/unix/all-you-need-to-know-about-unix-environment-variables.html) must be configured on the host system running the registration service:

* `VOTO_API_KEY` must be a valid API key.
* `VOTO_API_URL` must be set to `https://go.votomobile.org/api/v1`.
* `ULIZA_API_URL` must point to the Uliza API root url (e.g., `http://dev.uliza.fm/api/v1`).

The following optional variables can also be defined to override the default settings:

* `CALL_SCHEDULE_OFFSET`: Time to wait (in seconds) before scheduling a registration call (default: 600)
* `MIN_RESCHEDULE_DELAY`: Minimum time (in seconds) that must elapse between registration calls (default: 172800)

#### 1. Survey-Tree association

For a registration call to be scheduled when a participant responds to a VOTO survey question, the survey must first be associated with the registration tree in the Uliza system. The relation that defines this correspondence is managed from the `voto_survey_registration_tree` API endpoint, described in the [relevant section of the Uliza API documentation](http://dev.uliza.fm/api/docs/#voto_survey_registration_tree).

##### Details

Internally, the registration system relates surveys to trees through the `uliza_voto_survey_registration_tree` database table.

| Field          | Key | Extra          |
|----------------|-----|----------------|
| id             | PRI | auto_increment |
| voto_survey_id | UNI |                |
| voto_tree_id   |     |                |

We can use the following curl request to query this relation:

```bash
curl http://dev.ulia.fm/api/v1/voto_survey_registration_tree/ 
```

> **Tip:** If Python is installed, you can use the the [JSON Tool](https://docs.python.org/2/library/json.html) to pretty-print the output: `curl -s http://dev.uliza.fm/api/v1/voto_survey_registration_tree/ | python -m json.tool`

```json
[
    {
        "id": 1,
        "voto_survey_id": 115,
        "voto_tree_id": 6
    },
    {
        "id": 2,
        "voto_survey_id": 612,
        "voto_tree_id": 1142
    }
]
```
Or open `http://dev.uliza.fm/api/v1/voto_survey_registration_tree/` in a web browser to access the browsable API.

![Browsable API](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docs/assets/151211307188304.png)

Because of the `voto_survey_id` field uniqueness constraint, the data in the `uliza_voto_survey_registration_tree` table forms a [partial function](https://en.wikipedia.org/wiki/Partial_function), mapping surveys to trees. In the following example, we will consider the below tuple, which links the survey with `id` 512 to tree `id` 42. 

| id | voto_survey_id | voto_tree_id |
|----|----------------|--------------|
| 1  | 512            | 42           |

Assuming an entry does not already exist for this survey, the following API request can be used to create this association.

```bash
curl \
  -XPOST \
  -H 'Content-Type: application/json' \
  -d '{"voto_survey_id": 512, "voto_tree_id": 42}' \
  http://dev.uliza.fm/api/v1/voto_survey_registration_tree/
```

##### Updating a survey

Since only one registration tree can be associated with any given survey, to associate a tree with a survey which is already linked to another tree, you must use **PUT** or **PATCH** instead of **POST**.

```bash
curl \
  -XPATCH \
  -H 'Content-Type: application/json' \
  -d '{"voto_tree_id": 700}' \
  http://dev.uliza.fm/api/v1/voto_survey_registration_tree/512/
```

If you use **PUT**, the `voto_tree_id` field must match the id of the resource you are updating. The following request is not valid and will yield an error.

```bash
curl \
  -XPUT \
  -H 'Content-Type: application/json' \
  -d '{"voto_survey_id": 1, "voto_tree_id": 700}' \
  http://dev.uliza.fm/api/v1/voto_survey_registration_tree/512/
```

#### 2. Survey response

The Uliza registration process commences from when a respondent participates in a survey with an associated registration tree.

#### 3. Response webhook

In addition to the survey-tree association described under [Survey-Tree association](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Registration-process-overview#1-survey-tree-association), the VOTO survey must be configured to send webhooks to the registration API. Open the survey in VOTO, and under "Advanced Options"; 

* Enter `http://{__REG_SERVICE__}/responses` in the webhook "Destination" field, and
* Select **POST** in the "Method" drop-down.

Alternatively, if the survey is created programmatically, this can given as the `webhook_url` and `webhook_method` parameters.

```bash
curl \
  -X POST \
  -F "api_key=xxxxxxxxxxxxxxxxxxxxxxxxxx" \
  -F "survey_id=xx" \
  -F "send_to_phones=xxxxxxxxxxxx" \
  -F "webhook_url=http://dev.uliza.fm/responses" \
  -F 'webhook_method=POST' \
  https://go.votomobile.org/api/v1/outgoing_calls
```

#### 4. Create participant

If a participant with a phone number matching the subscriber from whom the response originates doesn't already exist in Uliza, one is first created. New participants will have their registaration status set to `'NOT_REGISTERED'`. A `voto_webhook_log` entry is created in the database for all incoming webhooks (independent of the result of processing the request).

#### 5. Create registration call

The system determines if a registration call should be scheduled based on the following criteria:

* Is the participant already registered?
* Has the participant previously declined to be registered with the service?
* Is a registration call already due for the participant?
* Did a call to the participant take place *recently* (see below for exact meaning)?

For a new call to be created in Uliza, the answer to all these questions must be negative. The time required between registration calls is determined by the `MIN_RESCHEDULE_DELAY` environment variable. This value is given in seconds. If this variable is not set, a default value of 172800 seconds (i.e., 48 hours) will be used.

#### 6. Schedule call

Next, if a call is created in step 5, an API request is made to scheduled the call with VOTO.

#### 7. Call status updates

Webhooks are not available for trees in VOTO, so instead the middleware must listen for status updates for the call itself. The endpoint responsible for this is passed along with the request to schedule the call, and doesn't have to be manually configured from VOTO.

#### 8. Register participant

Throughout the call lifecycle, status updates are sent to the `call_status_updates` endpoint, exposed by the registration service. These messages contain a delivery status code (documented [here](https://go.votomobile.org/apidoc/delivery_logs.html#delivery-status-codes)). The system will wait for a notification that the subscriber hung up the call (status code 6), and subsequently 

* Update the participant with the attributes captured during the registration call; and
* Set the participant's registration status to `'REGISTERED'`.
