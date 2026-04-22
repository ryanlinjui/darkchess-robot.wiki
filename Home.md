# Table of Contents
- [Introduction](#introduction)
- [Darkchess Code](#darkchess-code)
- [Brain Endpoint](#brain-endpoint)
    - [Request Format](#request-format)
    - [Success Response](#success-response)
    - [Error Response](#error-response)
- [Eye Endpoint](#eye-endpoint)
    - [Request Format](#request-format-1)
    - [Success Response](#success-response-1)
    - [Error Response](#error-response-1)

# Introduction
Darkchess (暗棋) or Banqi (Chinese: 半棋 pinyin: bànqí), or Blind Chess (盲棋), Half Chess is a two-player Chinese board game played on a 4×8 grid, or half of the xiangqi (Chinese chess) board. Most games last between ten and twenty minutes, but advanced games can last for an hour or more. Banqi is a social game, usually played for fun rather than serious competition.

> details rules [here](https://en.wikipedia.org/wiki/Banqi)

---

# Darkchess Code

To facilitate processing by computers, Darkchess uses simplified English characters to represent each piece. The character mapping is as follows:

| Code | Piece (Red Side) | Code | Piece (Black Side) | Code | Description |
|------|-------------------|------|--------------------|------|-------------|
| `K`  | 帥 (King)        | `k`  | 將 (King)       | `0`  | 空 (Empty)  |
| `G`  | 仕 (Guard)       | `g`  | 士 (Guard)       | `*`  | 暗 (Dark, Hidden) |
| `M`  | 相 (Minister)    | `m`  | 象 (Minister)      |      |             |
| `R`  | 俥 (Rook)        | `r`  | 車 (Rook)       |      |             |
| `N`  | 傌 (Knight)      | `n`  | 馬 (Knight)         |      |             |
| `C`  | 炮 (Cannon)      | `c`  | 包 (Cannon)        |      |             |
| `P`  | 兵 (Pawn)        | `p`  | 卒 (Pawn)       |      |             |

---

# API document
This document details the Darkchess Robot API, which offers two primary endpoints:
- **`brain`**: an AI endpoint that provides strategic actions for gameplay.
- **`eye`**: an image recognition endpoint that detects and identifies the board state.

---

# Brain Endpoint
Returns the best Darkchess action recommendations for the current board state based on the specified algorithm.

## Request Format
**URL**: `/brain/<algo>?board=<board>&eaten=<eaten>`  
**Method**: `GET`  

| Parameter | Type   | Description                                                             |
|-----------|--------|-------------------------------------------------------------------------|
| `algo`  | String | Specifies the algorithm to use for generating the next action. <br> **Available Endpoints**: <br> - `/brain/random` <br> - `/brain/min-max` ([Minimax Algorithm on Wikipedia](https://en.wikipedia.org/wiki/Minimax)) <br> - `/brain/alpha-beta` ([Alpha-Beta Pruning on Wikipedia](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning)) <br> - `/brain/ql` (tabular Q-learning) <br> - `/brain/ql-mcts` (Q-table + PUCT MCTS) <br> - `/brain/drl` (Deep Q-Network with TD bootstrap + league) <br> - `/brain/drl-mcts` (DQN + PUCT MCTS) |
| `board`   | String | Represents the current board state. <br> **Requirement**: Length = 32 chars (8×4 full mode) or 12 chars (3×4 small mode). The endpoint auto-detects mode from board length for the learning-based algorithms. |
| `eaten`   | String | **(Optional)** Indicates the pieces that have been captured, represented as a string. <br> **Requirement**: Length < 32 chars. |
| `depth`   | Integer | **(Optional, `/brain/min-max` and `/brain/alpha-beta` only)** Search depth (number of plies). <br> **Default**: `4`. Higher values give stronger play at the cost of latency (cost grows roughly `O(b^depth)` for min-max and `O(b^(depth/2))` for alpha-beta). |

**Request Example**:

```
GET /brain/alpha-beta?board=00*P00M*M*0*0c0**K00gk*R**P0PG**&eaten=ppprrmgPC&depth=6
GET /brain/drl-mcts?board=00*P00M*M*0*0c0**K00gk*R**P0PG**&eaten=ppprrmgPC
GET /brain/ql-mcts?board=00*P00M*M*&eaten=ppp          # 3x4 small mode (board length 12)
```

> Learning-based endpoints (`/brain/ql`, `/brain/ql-mcts`, `/brain/drl`, `/brain/drl-mcts`) load their trained weights from the Hugging Face Hub on first request (the model is cached in memory for subsequent calls). The corresponding repo is `ryanlinjui/darkchess-robot-brain-<ALGO>` for 8×4, or `ryanlinjui/darkchess-robot-brain-<ALGO>-small3x4` for 3×4.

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

<img width="500" alt="api-example-board" src="https://github.com/user-attachments/assets/97da0671-f725-47bc-a535-f3e3cf6dffca">

> example image

## Success Response

**Code**: `200 OK`

**Content Example**:
```
0*c*****c000G00k**pmN0***0*0P00*
```

| 0        | *        | c        | *        | *        | *        | *        | *        |
|----------|----------|----------|----------|----------|----------|----------|----------|
| c        | 0        | 0        | 0        | G        | 0        | 0        | k        |
|*         | *        | p        | m        | N        | 0        | *        | *        |
| *        | 0        | *        | 0        | P        | 0        | 0        | *        |

## Error Response

**Code**: `400 BAD REQUEST`
