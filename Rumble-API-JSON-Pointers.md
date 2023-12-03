## Endpoint: https://rumble.com/-livestream-api/get-data?key=

### Now
Returns unix timestamp.
* Now: `/now`

### Type
Returns string.
* Type: `/type`

### User ID
Returns string.
* User ID: `/user_id`

### Username
Returns string.
* Username: `/username`

### Channel ID
Returns integers.
* Channel ID: `/channel_id`

### Channel Name
Returns string.
* Channel Name: `/channel_name`

### Since
Returns null.
* Since: `/since`

### Max Number Results
Returns integers.
* Max Number Results: `/max_num_results`

### Followers
Returns object.
* Followers: `/followers`

### Number of Followers
Returns integers.
* Number of Followers: `/followers/num_followers`

### Number of Followers Total
Returns integers.
* Number of Followers Total: `/followers/num_followers_total`

### Latest Follower
Returns object
* Latest Follower: `/followers/latest_follower`

Returns string.
* Latest Follower Username: `/followers/latest_follower/username`

Returns string.
* Latest Follower Profile Pic URL: `/followers/latest_follower/profile_pic_url`

Returns date.
* Latest Follower Followed On: `/followers/latest_follower/followed_on`

### Recent Follows
Returns object.
* Recent Follows: `/followers/recent_followers`

### Recent Follows First

Ranges from 0, being first and 49 being the last.

Returns object.
* Recent Follows First: `/followers/recent_followers/0`

Returns string.
* Recent Follows First Username: `/followers/recent_followers/0/username`

Returns string.
* Recent Follows First Profile Pic URL: `/followers/recent_followers/0/profile_pic_url`

Returns date.
* Recent Follows First Followed On: `/followers/recent_followers/0/followed_on`

### Subscribers
Returns object.
* Subscribers: `/subscribers`

### Number of Subscribers
Returns integers.
* Number of Subscribers: `/subscribers/num_subscribers`

### Latest Subscriber
Returns object.
* Latest Subscriber: `/subscribers/latest_subscriber`

Returns string.
* Latest Subscriber Username: `/subscribers/latest_subscriber/username`

Returns string.
* Latest Subscriber Profile Pic URL: `/subscribers/latest_subscriber/profile_pic_url`

Returns integers.
* Latest Subscriber Amount Cents: `/subscribers/latest_subscriber/amount_cents`

Returns integers.
* Latest Subscriber Amount Dollars: `/subscribers/latest_subscriber/amount_dollars`

Returns date.
* Latest Subscriber Subscribed On: `/subscribers/latest_subscriber/subscribed_on`

### Recent Subscribers
Returns object.
* Recent Subscribers: `/subscribers/recent_subscribers`

### Recent Subscriber First
Returns object.
* Recent Subscriber First `/subscribers/recent_subscribers/0`

Returns string.
* Recent Subscriber First Username: `/subscribers/recent_subscribers/0/username`

Returns string.
* Recent Subscriber First Profile Pic URL: `/subscribers/recent_subscribers/0/profile_pic_url`

Returns integers.
* Recent Subscriber First Amount Cents: `/subscribers/recent_subscribers/0/amount_cents`

Returns integers.
* Recent Subscriber First Amount Dollars: `/subscribers/recent_subscribers/0/amount_dollars`

Returns date.
* Recent Subscriber First Subscribed On: `/subscribers/recent_subscribers/0/subscribed_on`

### Livestreams
Returns object.
* Livestreams: `/livestreams`

### Livestreams ID
Returns string.
* Livestreams ID: `/livestreams/0/id`

### Livestreams Title
Returns string.
* Livestreams Title: `/livestreams/0/title`

### Livestreams Created On
Returns date.
* Livestreams Created On: `/livestreams/0/created_on`

### Livestreams Is Live
Returns boolean.
* Livestreams Is Live: `/livestreams/0/is_live`

### Livestreams Visibility
Returns string.
* Livestream Visibility: `/livestreams/0/visibility`

### Livestreams Categories
Returns object.
* Livestreams Categories: `/livestreams/0/categories`

### Livestreams Categories Primary
Returns string.
* Livestreams Categories Primary: `/livestreams/0/categories/primary`

### Livestreams Categories Secondary
Returns string.
* Livestreams Categories Secondary: `/livestreams/0/categories/secondary`

### Livestreams Server URL
Returns string.
* Livestreams Server URL: `/livestreams/0/server_url`

### Livestreams Stream Key
Returns string.
* Livestreams Stream Key: `/livestreams/0/stream_key`

### Livestreams Likes
Returns integers.
* Livestreams Likes: `/livestreams/0/likes`

### Livestreams Dislikes
Returns integers.
* Livestreams Dislikes: `/livestreams/0/dislikes`

### Livestreams Watching Now
Returns integers.
* Livestreams Watching Now: `/livestreams/0/watching_now`

### Livestreams Chat
Returns object.
* Livestreams Chat: `/livestreams/0/chat`

### Livestreams Chat Latest Message
Returns object.
* Livestreams Chat Latest Message: `/livestreams/0/chat/latest_message`

Returns string.
* Livestreams Chat Latest Message Username: `/livestreams/0/chat/latest_message/username`

Returns object.
* Livestreams Chat Latest Message Badges: `/livestreams/0/chat/latest_message/badges`

Returns string.
* Livestreams Chat Latest Message Text: `/livestreams/0/chat/latest_message/text`

Returns date.
* Livestreams Chat Latest Message Created On: `/livestreams/0/chat/latest_message/created_on`

### Livestreams Chat Recent Messages
Returns object.
* Livestreams Chat Recent Messages: `/livestreams/0/chat/recent_messages`

### Livestreams Chat Recent Messages First
Ranges from 0 - 46 (From what data I (GG2015/GlobalGamer2015) have)

Returns object.
* Livestreams Chat Recent Messages First: `/livestreams/0/chat/recent_messages/0`

Returns string.
* Livestreams Chat Recent Messages First Username: `/livestreams/0/chat/recent_messages/0/username`

Returns object.
* Livestreams Chat Recent Messages First Badges: `/livestreams/0/chat/recent_messages/0/badges`

Returns string.
* Livestreams Chat Recent Messages First Text: `/livestreams/0/chat/recent_messages/0/text`

Returns date.
* Livestreams Chat Recent Messages First Created On: `/livestreams/0/chat/recent_messages/0/created_on`

### Livestreams Chat Latest Rant

Returns object.
* Livestreams Chat Latest Rant: `/livestreams/0/chat/latest_rant`

Returns string.
* Livestreams Chat Latest Rant Username: `/livestreams/0/chat/latest_rant/username`

Returns object.
* Livestreams Chat Latest Rant Badges: `/livestreams/0/chat/latest_rant/badges`

Returns string.
* Livestreams Chat Latest Rant Text: `/livestreams/0/chat/latest_rant/text`

Returns date.
* Livestreams Chat Latest Rant Created On: `/livestreams/0/chat/latest_rant/created_on`

Returns date.
* Livestreams Chat Latest Rant Expires On: `/livestreams/0/chat/latest_rant/expires_on`

Returns integers.
* Livestreams Chat Latest Rant Amount Cents: `/livestreams/0/chat/latest_rant/amount_cents`

Returns integers.
* Livestreams Chat Latest Rant Amount Dollars: `/livestreams/0/chat/latest_rant/amount_dollars`

### Livestreams Chat Recent Rants

Returns object.
* Livestreams Chat Recent Rants: `/livestreams/0/chat/recent_rants`

### Livestreams Chat Recent Rants First

Returns object.
* Livestreams Chat Recent Rants First: `/livestreams/0/chat/recent_rants/0`

Returns string.
* Livestreams Chat Recent Rants First Username: `/livestreams/0/chat/recent_rants/0/username`

Returns object.
* Livestreams Chat Recent Rants First Badges: `/livestreams/0/chat/recent_rants/0/badges`

Returns string.
* Livestreams Chat Recent Rants First Text: `/livestreams/0/chat/recent_rants/0/text`

Returns date.
* Livestreams Chat Recent Rants First Created On: `/livestreams/0/chat/recent_rants/0/created_on`

Returns date.
* Livestreams Chat Recent Rants First Expired On: `/livestreams/0/chat/recent_rants/0/expired_on`

Returns integers.
* Livestreams Chat Recent Rants Amount Cents: `/livestreams/0/chat/recent_rants/0/amount_cents`

Returns integers.
* Livestreams Chat Recent Rants Amount Dollars: `/livestreams/0/chat/recent_rants/0/amount_dollars`