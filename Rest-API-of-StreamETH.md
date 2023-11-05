### Base URL

```arduino
https://app.streameth.org
```

## **Get Event Information**

Retrieves information about a specific event within an organization.

### **Endpoint**

```bash
GET /api/organizations/{organizationId}/events/{eventId}
```

### **Request URL**

```bash
https://app.streameth.org/api/organizations/{organizationId}/events/{eventId}
```

### **Path Parameters**

- **organizationId** (string, required) - The ID of the organization.
- **eventId** (string, required) - The ID of the event.

### **Response**

If successful, the API will return a JSON object with the following structure:

```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "start": "Date",
  "end": "Date",
  "location": "string",
  "logo": "string",
  "banner": "string",
  "startTime": "string",
  "endTime": "string",
  "organizationId": "string",
  "dataImporter": ["IDataImporter"],
  "eventCover": "string",
  "archiveMode": "boolean",
  "website": "string",
  "timezone": "string",
  "accentColor": "string",
  "dataExporter": ["IDataExporter"]
}
```

If an error occurs or the requested event is not found, the API will return an error message.

### **Example**

### Request

```bash
GET /api/organizations/devconnect/events/autonomous_worlds_assembly
```

### Response

```json
{
  "id": "unique_id",
  "name": "Autonomous Worlds Assembly",
  "description": "An event discussing the future of autonomous systems.",
  "start": "2023-11-01T09:00:00Z",
  "end": "2023-11-03T18:00:00Z",
  "location": "Virtual",
  "organizationId": "devconnect",
  "timezone": "Europe/Istanbul",
  "website": "https://example.com/autonomous_worlds_assembly",
  "accentColor": "#4285F4"
}
```

## **Get All Speakers for an Event**

Retrieves a list of all speakers for a specific event.

### **Endpoint**

```bash
GET /api/organizations/{organizationId}/events/{eventId}/speakers
```

### **Path Parameters**

- **organizationId** (string, required) - The ID of the organization.
- **eventId** (string, required) - The ID of the event.

### **Response**

If successful, the API will return a JSON array containing objects with the following structure:

```json
[
  {
    "id": "string",
    "name": "string",
    "bio": "string",
    "eventId": "string",
    "twitter": "string",
    "github": "string",
    "website": "string",
    "photo": "string",
    "company": "string"
  }
]
```

If an error occurs or no speakers are found for the event, the API will return an empty JSON array.

### **Example**

### Request

```bash
GET /api/organizations/devconnect/events/autonomous_worlds_assembly/speakers
```

### Response

```json
[
  {
    "id": "speaker_id_1",
    "name": "John Doe",
    "bio": "Speaker bio goes here.",
    "eventId": "unique_id",
    "twitter": "@johndoe",
    "github": "johndoe",
    "website": "https://example.com/johndoe",
    "photo": "https://example.com/johndoe/photo.jpg",
    "company": "Example Company"
  },
  {
    "id": "speaker_id_2",
    "name": "Jane Smith",
    "bio": "Speaker bio goes here.",
    "eventId": "unique_id",
    "twitter": "@janesmith",
    "github": "janesmith",
    "website": "https://example.com/janesmith",
    "photo": "https://example.com/janesmith/photo.jpg",
    "company": "Example Company"
  }
]
```

## **Get All Stages for an Event**

Retrieves a list of all stages for a specific event.

### **Endpoint**

```bash
GET /api/organizations/{organizationId}/events/{eventId}/stages
```

### **Path Parameters**

- **organizationId** (string, required) - The ID of the organization.
- **eventId** (string, required) - The ID of the event.

### **Response**

If successful, the API will return a JSON array containing objects with the following structure:

```json
[
  {
    "id": "string",
    "name": "string",
    "eventId": "string",
    "streamSettings": {
						"streamId": "string",
							}
    "plugins": [name: "string"],
    "order": "number"
  },
]
```

If an error occurs or no stages are found for the event, the API will return an empty JSON array.

### **Example**

### Request

```bash
GET /api/organizations/devconnect/events/autonomous_worlds_assembly/stages
```

### Response

```json
[
  {
    "id": "stage_id_1",
    "name": "Main Stage",
    "eventId": "unique_id",
    "streamSettings": {...},
    "plugins": [{...}],
    "order": 1
  },
  {
    "id": "stage_id_2",
    "name": "Workshop Stage",
    "eventId": "unique_id",
    "streamSettings": {...},
    "plugins": [{...}],
    "order": 2
  }
]
```

## **Get All Sessions for an Event**

Retrieves a list of all sessions for a specific event based on search parameters.

### **Endpoint**

```bash
GET /api/organizations/{organizationId}/events/{eventId}/sessions
```

### **Path Parameters**

- **organizationId** (string, required) - The ID of the organization.
- **eventId** (string, required) - The ID of the event.

### **Query Parameters**

- **timestamp** (string, optional) - Timestamp for the session.
- **stage** (string, optional) - Stage for the session.
- **date** (string, optional) - Date for the session.

### **Response**

If successful, the API will return a JSON array containing objects with the following structure:

```json
[
  {
    "id": "string",
    "name": "string",
    "description": "string",
    "start": "number",
    "end": "number",
    "stageId": "string",
    "speakers": [Speaker],
    "source": "ISource",
    "playback": "IPlayback",
    "videoUrl": "string",
    "playbackId": "string",
    "eventId": "string",
    "track": ["string"],
    "coverImage": "string"
  }
]

```

If an error occurs or no sessions are found for the event, the API will return an empty JSON array.

### **Example**

### Request

```sql
GET /api/organizations/devconnect/events/autonomous_worlds_assembly/sessions?timestamp=123456789&stage=main&date=2023-11-0
```

### Response

```json
[
  {
    "id": "session_id_1",
    "name": "Session 1",
    "description": "Description of session 1.",
    "start": 1636114800,
    "end": 1636118400,
    "stageId": "main",
    "speakers": [{...}, {...}],
    "source": {...},
    "playback": {...},
    "videoUrl": "https://example.com/session1",
    "playbackId": "playback_id_1",
    "eventId": "unique_id",
    "track": ["track1", "track2"],
    "coverImage": "https://example.com/session1/cover.jpg"
  },
  {
    "id": "session_id_2",
    "name": "Session 2",
    "description": "Description of session 2.",
    "start": 1636118400,
    "end": 1636122000,
    "stageId": "workshop",
    "speakers": [{...}],
    "source": {...},
    "playback": {...},
    "videoUrl": "https://example.com/session2",
    "playbackId": "playback_id_2",
    "eventId": "unique_id",
    "track": ["track2"],
    "coverImage": "https://example.com/session2/cover.jpg"
  }
]
```