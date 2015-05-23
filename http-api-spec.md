# Http API Specification

## Request (Inbound)
**All responses are obtained as application/json.**

| Method | Path | Request Content | Response |
| :----: | :--: | :-------------: | :------: |
| GET | `/` | (none) | [Prism API Status](prism-api-status) |
| GET | `/articles` | [Articles Search Params](articles-search-params) | [Articles List Request Result](articles-list-request-result) |
| GET | `/articles/:id` | (none) | [Article Content Request Result](article-content-request-result) |
| POST | `/articles/:id` | [Article Content Params](article-content-params) | [Minimal Request Result](minimal-request-result) |
| PUT  | `/articles/:id` | [Article Content Params](article-content-params) | [Minimal Request Result](minimal-request-result) |
| DELETE | `/articles/:id` | [Article Content Params](article-content-params) | [Minimal Request Result](minimal-request-result) |


## Common Request Parameters
**All requests to the prism api have to contain following parameters.**

| Parameter | Description |
| :-------: | :---------: |
| user_id | Requesting User ID |