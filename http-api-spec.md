# Http API Specification

## Request (Inbound)
**All responses are obtained as application/json.**

| Method | Path | Request Content | Response |
| :----: | :--: | :-------------: | :------: |
| GET | `/` | (none) | Prism server status |
| GET | `/articles` | Article Search Params | [Articles Request Result](articles-request-result) |
| PUT | `/articles/:id` | Article Content Params | [Minimal Request Result](minimal-request-result) |

## Common Request Parameters
**All requests to prism have to contain following parameters.**

| Parameter | Description |
| :-------: | :---------: |
| user_id | Requesting User ID |