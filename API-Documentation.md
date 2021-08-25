## Food Images
- Create an image by a specific user
  - `POST /api/images/<int:user_id>`
- View all recent images by all users
  - `GET /api/images`
- View all images by a specific user
  - `GET /api/images/<int:userid>`
- View a specific image by a specific user
  - `GET /api/images/<int:image_id>/<int:userid>`
- Delete specific image by a specific user
  - `DELETE /api/images/<int:image_id>/<int:userid>`

## Comments
- Post a comment by a specific user on a specific photo
  - `POST /api/comments/user/<int:user_id>/<int:image_id>`
- View all comments for a specific photo
  - `GET /api/comments/images/<int:image_id>`
- View a comment by a specific user on a specific photo
  - `GET /api/comments/user/<int:user_id>/<int:image_id>`
- Edit a comment by a specific user on a specific photo
  - `PUT /api/comments/<int:comment_id>`
- Delete a comment by a specific user on a specific photo
  - `DELETE /api/comments/<int:comment_id>`

## Likes
- Create a like by a specific user on a specific photo
  - `POST /api/likes/<int:user_id>/<int:image_id>`
- View all likes for a specific photo
  - `GET /api/likes/images/<int:image_id>`
- Undo a like by a specific user on a specific photo
  - `DELETE /api/likes/<int:likes_id>`

## Follows
- Create a follow from one user profile to another
  - `POST /api/follows/<int:follower_id>/<int:following_id>`
- View all followings of a user
  - `GET /api/follows/<int:follower_id>`
- View all followers of a user (query for this specific user's following_id)
  - `GET /api/follows/<int:following_id>`
- Delete a follow from one user profile to another
  - `DELETE /api/follows/<int:follows_id>`