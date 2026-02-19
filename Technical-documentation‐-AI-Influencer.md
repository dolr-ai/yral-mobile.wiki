Design - https://www.figma.com/design/f4Qen1JzNK1budoKSQ4YlQ/AI-influencer-chatbot?node-id=20-1105&p=f&m=dev

Dividing this feature in three parts for better understanding and tracking

Create a new influencer & switch profile

Chat with influencers

Discover influencers

Create a new influencer & switch profile

Here are the attached links for this part.

https://docs.google.com/document/d/1oVBXDoh1s3IA2Aa7Tjp3duMM5dhVbZ7x5iZpPum1C-w/edit?tab=t.n0g5y51bcm5k

https://chat.yral.com/staging/docs

Video generation - https://offchain.yral.com/swagger-ui/#/VideoGen%20V2

Joel will update this section with profile creation doc.

Chat with influencers

Conversation screen UI/UX changes are pretty straightforward and requires only app side change.

Listing down API & web socket for inbox screen:

GET conversations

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
    },
    {
      "id": "conv_77c2e1",
      "sender": {
        "display_name": "Team YRAL",
        "profile_image_url": "https://cdn.example.com/profiles/team-yral.png",
        "is_online": false,
        "is_typing": false
      },
      "unread_count": 1,
      "last_message": {
        "id": "msg_703",
        "status": "delivered",
        "conversation_id": "conv_77c2e1",
        "role": "sender",
        "content": "How can we help you?",
        "message_type": "text",
        "media_urls": [],
        "audio_url": null,
        "audio_duration_seconds": null,
        "token_count": 5,
        "created_at": "2026-01-22T06:30:00Z"
      }
    },
    {
      "id": "conv_55d901",
      "sender": {
        "display_name": "Dr. Aryan",
        "profile_image_url": "https://cdn.example.com/profiles/aryan.jpg",
        "is_online": false,
        "is_typing": false
      },
      "unread_count": 0,
      "last_message": {
        "id": "msg_704",
        "status": "read",
        "conversation_id": "conv_55d901",
        "role": "sender",
        "content": "Can you suggest me some medi...",
        "message_type": "text",
        "media_urls": [],
        "audio_url": null,
        "audio_duration_seconds": null,
        "token_count": 6,
        "created_at": "2026-01-21T18:20:00Z"
      }
    },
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
  ]
}

Web socket to update conversations real time on inbox screen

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

POST update_status (this will be called on opening conversation to mark message as read

Sample request
{
  "conversation_id": "conv_9f3a2b",
  "read_at": "2026-01-22T13:25:00Z"
}

Discover influencers

Need an API to fetch list of influencers with their last uploaded video details. Order in which influencers is to be shown can be found in the PRD and please connect with Harshita for more clarification.

// existing models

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

// We can club them and send an array of influencers for app to consume


Need an API to fetch feed which only have AI influencers, please use the existing schema that we use for feed currently.