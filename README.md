# Stocks Serverless Pipeline

This project will ultimately implement a serverless AWS pipeline to track the top moving stocks from a predefined watchlist and determine the stock with the highest % change each day.

## Architecture

EventBridge -> Ingest Lambda -> DynamoDB  
Frontend (S3) -> API Gateway -> API Lambda -> DynamoDB

## Tech Stack

- Terraform (Infrastructure as Code)
- AWS Lambda
- DynamoDB
- API Gateway
- S3 Static Hosting

## File Structure

Note that AWS lambda retrevial API logic and injest chron logic are separated.

```
.
├── README.md
├── frontend
│   ├── index.html
│   ├── script.js
│   └── styles.css
├── lambdas
│   ├── api
│   │   ├── handler.py
│   │   └── requirements.txt
│   └── ingest
│       ├── handler.py
│       └── requirements.txt
└── terraform
    ├── main.tf
    ├── outputs.tf
    ├── provider.tf
    ├── variables.tf
    └── versions.tf
```