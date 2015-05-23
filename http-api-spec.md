# Http API Specification


## Request(Inbound)

| Method | Path | Request Content | Response |
| :----: | :--: | :-------------: | :------: |
| POST | `/` | application/json | no response |

## Reqest Params

| Parameter | Default | Description |
| :-------: | :-----: | :---------: |
| from_addr | (not required) | |
| to_addr | (required) | Mail receiver |
| subj | (required) | Mail subject |
| body | (required) | Mail body |