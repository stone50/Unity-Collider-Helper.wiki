# `struct CastResult2D{}`
```
CastResult2D
{
     bool success,
     Vector2 ray,
     Vector2 hitPoint,
     Collider2D hitCollider
}
```
### Description
This is a struct to hold information about collisions.

### Fields
`success`

`true` is there was a collision, otherwise `false`

<br/>

`ray`

the difference between `hitPoint` and the point on the shape that hit it

<br/>

`hitPoint`

the point that was hit

<br/>

`hitCollider`

the collider that was hit

only used when multicasting with colliders