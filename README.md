# RU Menu Sender

Go WhatsApp sender for UFPR university restaurant menus. Part of the [ru-menu](https://github.com/ghlps/ru-menu) project.

## Data Flow

```text
UFPR restaurant website -> ru-menu-scraper -> DynamoDB/S3 -> ru-menu-sender -> WhatsApp
```

This service receives scraper events, formats menu data, and sends text or image messages to WhatsApp channels.

## Features

- Formats daily menus for WhatsApp.
- Marks changed meals and displays calorie ranges.
- Sends menu text or menu images.
- Uses whatsmeow for WhatsApp connectivity.
- Persists the WhatsApp session in SQLite and S3.
- Runs locally or as an AWS Lambda function.

## Local Setup

Requirements: Go 1.26+ and AWS credentials.

Create `.env`:

```env
AWS_REGION=sa-east-1
AWS_ACCESS_KEY_ID=dummy
AWS_SECRET_ACCESS_KEY=dummy
S3_BUCKET_NAME=your-bucket
DB_FILE_NAME=session.db
```

Set the scraper event in `event.json`.

Run:

```bash
go run .
```

An existing WhatsApp session database is required in S3.

## AWS Lambda

Build the Lambda package:

```bash
GOOS=linux GOARCH=arm64 go build -o bootstrap .
zip deployment.zip bootstrap
```

The Lambda receives the scraper event with `requestPayload` and `responsePayload` values.
