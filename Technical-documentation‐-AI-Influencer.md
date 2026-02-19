# AI Influencer Chatbot

**Design:** [Figma](https://www.figma.com/design/f4Qen1JzNK1budoKSQ4YlQ/AI-influencer-chatbot?node-id=20-1105&p=f&m=dev)

---

## Overview

This feature is divided into three parts:

1. Create a new influencer & switch profile
2. Chat with influencers
3. Discover influencers

---

## 1. Create a New Influencer & Switch Profile

**References:**
- [PRD / Spec Doc](https://docs.google.com/document/d/1oVBXDoh1s3IA2Aa7Tjp3duMM5dhVbZ7x5iZpPum1C-w/edit?tab=t.n0g5y51bcm5k)
- [Staging API Docs](https://chat.yral.com/staging/docs)
- [Video Generation API](https://offchain.yral.com/swagger-ui/#/VideoGen%20V2)

> **Note:** Joel will update this section with the profile creation doc.

---

## 2. Chat with Influencers

Conversation screen UI/UX changes are app-side only.

### APIs & WebSockets

#### `GET /conversations`

Returns a list of conversations for the inbox screen.

<details>
<summary>Sample Response</summary>
```json
{
  "conversations": [
    {
      "id": "conv_9f3a2b",
      "sender": {
        "display_name": "Kabir Malhotra",
        "profile_image_url": "https://cdn.example.com/profiles/kabir.jpg",
        "is_online": true,
        "is_typing": true
      },
      "unread_count": 3,
      "last_message": {
        "id": "msg_701",
        "status": "delivered",
        "conversation_id": "conv_9f3a2b",
        "role": "sender",
        "content": "Typing...",
        "message_type": "text",
        "media_urls": [],
        "audio_url": null,
        "audio_duration_seconds": null,
        "token_count": 2,
        "created_at": "2026-01-22T12:11:45Z"
      }
    },
    {
      "id": "conv_1ab8c9",
      "sender": {
        "display_name": "Ira Bansal",
        "profile_image_url": "https://cdn.example.com/profiles/ira.jpg",
        "is_online": true,
        "is_typing": false
      },
      "unread_count": 0,
      "last_message": {
        "id": "msg_702",
        "status": "read",
        "conversation_id": "conv_1ab8c9",
        "role": "sender",
        "content": "I have your charts ready with me.",
        "message_type": "text",
        "media_urls": [],
        "audio_url": null,
        "audio_duration_seconds": null,
        "token_count": 8,
        "created_at": "2026-01-22T10:30:00Z"
      }
    }
  ]
}
```

</details>

---

#### WebSocket — Inbox Real-Time Updates

Pushes conversation updates in real time to the inbox screen.

<details>
<summary>Sample Payload</summary>
```json
{
  "id": "conv_0c8b4a",
  "sender": {
    "display_name": "Inaya Verma",
    "profile_image_url": "https://cdn.example.com/profiles/inaya.jpg",
    "is_online": false,
    "is_typing": false
  },
  "unread_count": 0,
  "last_message": {
    "id": "msg_705",
    "status": "read",
    "conversation_id": "conv_0c8b4a",
    "role": "sender",
    "content": "How did your event go?",
    "message_type": "text",
    "media_urls": [],
    "audio_url": null,
    "audio_duration_seconds": null,
    "token_count": 5,
    "created_at": "2026-01-21T16:05:00Z"
  }
}
```

</details>

---

#### `POST /update_status`

Called when opening a conversation to mark messages as read.

<details>
<summary>Sample Request</summary>
```json
{
  "conversation_id": "conv_9f3a2b",
  "read_at": "2026-01-22T13:25:00Z"
}
```

</details>

---

## 3. Discover Influencers

### Requirements

- API to fetch list of influencers with their last uploaded video details.
- Ordering logic is defined in the PRD — contact **Harshita** for clarification.
- API to fetch a feed containing **only AI influencer** videos, using the existing feed schema.

### Data Models

#### `Influencer`
```kotlin
data class Influencer(
    val id: String,
    val name: String,
    val displayName: String,
    val avatarUrl: String,
    val description: String,
    val category: String,
    val status: InfluencerStatus,
    val createdAt: String,
    val conversationCount: Int?,
)
```

#### `FeedDetails`
```kotlin
data class FeedDetails(
    val postID: String,
    val videoID: String,
    val canisterID: String,
    val principalID: String,
    val url: String,
    val hashtags: List<String>,
    val thumbnail: String,
    val viewCount: ULong,
    val bulkViewCount: ULong? = null,
    val displayName: String,
    val postDescription: String,
    var profileImageURL: String?,
    var likeCount: ULong,
    var isLiked: Boolean,
    var nsfwProbability: Double?,
    val isFollowing: Boolean,
    val isFromServiceCanister: Boolean,
    val userName: String?,
) {
    fun isNSFW(): Boolean = (nsfwProbability ?: 0.0) > NSFW_PROBABILITY

    companion object {
        const val NSFW_PROBABILITY = 0.4
    }
}
```

> **Note:** `Influencer` and `FeedDetails` can be clubbed and returned as an array for the app to consume.