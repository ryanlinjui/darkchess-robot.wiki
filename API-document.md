# Abstract
This document details the Darkchess Robot API, which offers two primary endpoints:
- **`brain`**: an AI endpoint that provides strategic actions for gameplay.
- **`eye`**: an image recognition endpoint that detects and identifies the board state.

# Table of Contents
- [Brain Endpoint](#brain-endpoint)
    - [Request Format](#request-format)
    - [Success Response](#success-response)
    - [Error Response](#error-response)
- [Eye Endpoint](#eye-endpoint)
    - [Request Format](#request-format-1)
    - [Success Response](#success-response-1)
    - [Error Response](#error-response-1)

# Brain Endpoint
Returns the best Darkchess action recommendations for the current board state based on the specified algorithm.

## Request Format
**URL**: `/brain/<algo>?board=<board>&eaten=<eaten>`  
**Method**: `GET`  

| Parameter | Type   | Description                                                             |
|-----------|--------|-------------------------------------------------------------------------|
| `algo`  | String | Specifies the algorithm to use for generating the next action. <br> **Available Endpoints**: <br> - `/brain/random` <br> - `/brain/min-max` ([Minimax Algorithm on Wikipedia](https://en.wikipedia.org/wiki/Minimax)) <br> - `/brain/alpha-beta` ([Alpha-Beta Pruning on Wikipedia](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning)) |
| `board`   | String | Represents the current board state as a 32-character string. <br> **Requirement**: Length = 32 chars. |
| `eaten`   | String | **(Optional)** Indicates the pieces that have been captured, represented as a string. <br> **Requirement**: Length < 32 chars. |

**Request Example**:

```
GET /brain/min-max?board=00*P00M*M*0*0c0**K00gk*R**P0PG**&eaten=ppprrmgPC
```

| 0        | 0        | *        | P        | 0        | 0        | M        | *        |
|----------|----------|----------|----------|----------|----------|----------|----------|
| M        | *        | 0        | *        | 0        | c        | 0        | *        |
| *        | K        | 0        | 0        | g        | k        | *        | R        |
| *        | *        | P        | 0        | P        | G        | *        | *        |

**eaten: p, p, p, r, r, m, g, P, C**

<img width="500" alt="api-example-board" src="https://github.com/user-attachments/assets/5e0718ce-dd07-4be0-8c74-98cb472f1236">

> example image

## Success Response

**Code**: `200 OK`

**Content Example**:
```json
{
    "black": [13,29],
    "red": [17,18]
}
```

> black: c(包) eats G(仕), red: K(帥) moves to the right

## Error Response

**Code**: `400 BAD REQUEST`

---

# Eye Endpoint

Returns the recognized Darkchess image from the provided live camera URL or image URL.

## Request Format

**URL**: `/eye/<mode>?img=<img>`  
**Method**: `GET`  

| Parameter | Type   | Description                                                                                          |
|-----------|--------|------------------------------------------------------------------------------------------------------|
| `mode`    | String | Specifies the recognition mode. <br> **Available Options**: <br> - `single-chess`: Recognition of a single piece image. <br> - `full-board`: Recognition of the Darkchess board. |
| `img`     | String | The URL of the image or live camera.                                                 |

**Request Example**:
```
GET /eye/full-board?img=http://192.168.1.141:8081
```

<img width="500" alt="api-example-board" src="https://github.com/user-attachments/assets/3b7d40b1-37b1-4d66-819f-1f27d788e9ab">

> example image

## Success Response

**Code**: `200 OK`

**Content Example**:
```json
{
    "board": "0000m00000**0000*p000k0000000000"
}
```

| 0        | 0        | 0        | 0        | m        | 0        | 0        | 0        |
|----------|----------|----------|----------|----------|----------|----------|----------|
| 0        | 0        | *        | *        | 0        | 0        | 0        | 0        |
| *        | p        | 0        | 0        | 0        | k        | 0        | 0        |
| 0        | 0        | 0        | 0        | 0        | 0        | 0        | 0        |

## Error Response

**Code**: `400 BAD REQUEST`
