# Http API Specification

## Request (Inbound)
**All responses are obtained as application/json.**

| Method | Path | Request Content | Response |
| :----: | :--: | :-------------: | :------: |
| GET | `/` | (none) | Prism server status |
| GET | `/articles` | Article Search Params | [Articles List Request Result](articles-list-request-result) |
| GET | `/articles/:id` | (none) | [Article Content Request Result](article-content-request-result) |
| POST | `/articles/:id` | Article Content Params | [Minimal Request Result](minimal-request-result) |
| PUT  | `/articles/:id` | Article Content Params | [Minimal Request Result](minimal-request-result) |
| DELETE | `/articles/:id` | Article Content Params | [Minimal Request Result](minimal-request-result) |


## Common Request Parameters
**All requests to prism have to contain following parameters.**

| Parameter | Description |
| :-------: | :---------: |
| user_id | Requesting User ID |