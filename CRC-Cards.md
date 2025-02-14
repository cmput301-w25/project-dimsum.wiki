## User CRC card:
| **User** |   |
|---------------------|----------------|
| - Manage user identity (username)  | - Profile  |
| - Own and manage the user's Profile | - MoodHistory |
| - Track which users they follow and which users follow them | - FollowManager |
| - Grant or revoke permission for followers to view mood events |  |

## Profile CRC card:
| **Profile** |   |
|---------------------|----------------|
| - Store profile details  | - User |
| - Provide additional data that personalizes the account |  |

## MoodEvent CRC card:
| **MoodEvent** |   |
|---------------------|----------------|
| - Store information about a single mood occurrence  | - Mood  |
| - Emotional state | - Location |
| - Date and time of occurrence | - Photo  |
| - Optional trigger (textual reason, photo) |  |
| - Optional social situation (alone, with one other person, with two to several, crowd) |  |
| - Optional location data |  |
| - Editing or deleting the Moodevent |  |

## MoodHistory CRC card:
| **MoodHistory** |   |
|---------------------|----------------|
| - Maintain a collection of MoodEvent instances belonging to a user  | - MoodEvent  |
| - Enable adding, editing, or removing mood events (online or offline) | - User |
| - Filter by Date range  | - StorageManager  |
| - Filter by Emotional state|  |
| - Filter by Keyword search in textual reasons|  |
| - Manage synchronization between local storage and remote storage if offline/online transitions occur |  |

## FollowManager CRC card:
| **FollowManager** |   |
|---------------------|----------------|
| - Handle the logic of following and being followed by other User objects  | - User  |
| - Retrieve the followed users’ most recent MoodEvents for display | - MoodEvent |
| - Provide filtering on those followed mood events (date range, emotional state, keyword) | - MoodHistory |

## Mood CRC card:
| **Mood** |   |
|---------------------|----------------|
| - Encapsulate distinct emotional states (anger, confusion, disgust, fear, happiness, sadness, shame, surprise)  | - MoodEvent |
| - Provide a consistent icon/emoticon and color for each emotional state |  |

## Location CRC card:
| **Location** |   |
|---------------------|----------------|
| - Store latitude, longitude  | - MoodEvent  |
| - Provide location-based calculations | - Mapping |

## Photo CRC card:
| **Photo** |   |
|---------------------|----------------|
| - Manage image data (ensuring it is below 65536 bytes, per requirement)  | - MoodEvent  |
| | - StorageManager |

## StorageManager CRC card:
| **StorageManager** |   |
|---------------------|----------------|
| - Provide persistent storage for MoodEvents, User profiles, follow relationships, and photos| - User  |
| - Handle synchronization logic when the device goes offline and then online again | - MoodHistory |
| | - MoodEvent |
| | - FollowManager |