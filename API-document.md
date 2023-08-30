# Brain
Return valid and determination move by given algorithm in list below:

- **random**
- **min-max**
- **alpha-beta**

## Format

**URL** : `/brain`

**Method** : `POST`

**Data constraints**

```json
{
    "algorithm": "[name of algorithm in list above]", // string
    "board": "[darkchess board state]", // char[32]
    "eaten": "[in game state that darkchess got eaten]" // string, optional
}
```

**Data example**

```json
{
    "algorithm": "min-max",
    "board": "00*P00M*M*0*0c0**K00gk*R**P0PG**",
    "eaten": "ppprrmgPC"
}
```
![example_board](https://github.com/ryanlinjui/darkchess-robot/blob/main/assets/images/api-example-board.png)
> Data example board

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "black": [13,29], // c(包) eat G(仕)
    "red": [17,18] // K(帥) move to right
}
```

## Error Response

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "error": "brain data issue occur"
}
```

---

# Eye
Return recognize board state by given image

## Format

**URL** : `/eye`

**Method** : `POST`

**Data constraints**

```
image frame file
```

**Data example**

<img src="https://datasets-server.huggingface.co/cached-assets/ryanlinjui/darkchess-robot/--/default/train/40/image/image.jpg" width="50%" height="50%">

> Data example camera image frame

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "board": "0000m00000**0000*p000k0000000000"
}
```

## Error Response

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "error": "image data error"
}
```

## Format

**URL** : `/eye/url`

**Method** : `POST`

**Data constraints**

```json
{
    "url": "[URL of image]"
}
```

**Data example**

```json
{
    "url": "https://datasets-server.huggingface.co/cached-assets/ryanlinjui/darkchess-robot/--/default/train/40/image/image.jpg"
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "board": "0000m00000**0000*p000k0000000000"
}
```

## Error Response

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "error": "url of image error"
}
```