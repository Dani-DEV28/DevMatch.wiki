# Database Schema

DevMatch uses PostgreSQL via InsForge. Below are the core tables.

## Users

Stores GitHub profile data and personality classification.

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  github_id TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  avatar_url TEXT,
  bio TEXT,
  location TEXT,
  html_url TEXT,
  
  -- Personality classification
  personality_type TEXT,
  personality_title TEXT,
  personality_description TEXT,
  personality_rarity VARCHAR(50),
  
  -- Extended profile
  archetype VARCHAR(50),
  domain_interests JSONB DEFAULT '[]',
  builder_philosophy VARCHAR(50),
  ai_workflow VARCHAR(50),
  dream_project TEXT,
  project_status VARCHAR(50) DEFAULT 'exploring',
  looking_for_roles JSONB DEFAULT '[]',
  availability VARCHAR(50),
  experience_level VARCHAR(50),
  linkedin_url TEXT,
  google_scholar_url TEXT,
  skill_breakdown JSONB
);
```

## Skills

Individual skills extracted from GitHub repos.

```sql
CREATE TABLE skills (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  skill_name TEXT NOT NULL,
  skill_count INTEGER DEFAULT 1
);
```

**Indexes:**
- `skills_user_id_fkey` — Foreign key to users

## Events

Community events from Luma/Meetup.

```sql
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_url TEXT,
  event_name TEXT NOT NULL,
  event_date TIMESTAMP,
  event_description TEXT,
  platform TEXT,
  host_user_id UUID REFERENCES users(id),
  join_code TEXT UNIQUE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Event Participants

Many-to-many relationship between users and events.

```sql
CREATE TABLE event_participants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID REFERENCES events(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  joined_at TIMESTAMP DEFAULT NOW()
);
```

## Realtime Channels (InsForge)

Managed by InsForge for WebSocket pub/sub.

```sql
-- Channel definitions
CREATE TABLE realtime.channels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  pattern TEXT UNIQUE NOT NULL,      -- e.g., 'matches:user:%'
  description TEXT,
  webhook_urls TEXT[],
  enabled BOOLEAN DEFAULT true
);

-- Message audit log
CREATE TABLE realtime.messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_name TEXT NOT NULL,
  channel_id UUID REFERENCES realtime.channels(id),
  channel_name TEXT NOT NULL,
  payload JSONB,
  sender_type TEXT,                  -- 'system' or 'user'
  sender_id UUID,
  ws_audience_count INTEGER,
  wh_audience_count INTEGER,
  wh_delivered_count INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Triggers

### Skill → Personality Update

When skills change, update the user's personality classification.

```sql
CREATE TRIGGER skills_update_personality
  AFTER INSERT OR UPDATE OR DELETE ON skills
  FOR EACH ROW
  EXECUTE FUNCTION trigger_update_personality();
```

### New User Match Notification

When a user joins, notify existing users with matching skills.

```sql
CREATE TRIGGER user_joined_match_trigger
  AFTER INSERT ON users
  FOR EACH ROW
  EXECUTE FUNCTION notify_new_user_match();
```

## Entity Relationship Diagram

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│    users    │◄──────┤   skills    │       │    events   │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (PK)     │       │ id (PK)     │       │ id (PK)     │
│ github_id   │       │ user_id(FK) │       │ event_name  │
│ name        │       │ skill_name  │       │ event_date  │
│ location    │       │ skill_count │       │ join_code   │
│ personality │       └─────────────┘       │ host_user_id│◄─┐
└─────────────┘                             └─────────────┘  │
                                                             │
┌────────────────────────────────────────────────────────────┘
│
▼
┌─────────────────────┐
│  event_participants │
├─────────────────────┤
│ id (PK)             │
│ event_id (FK)       │
│ user_id (FK)        │
│ joined_at           │
└─────────────────────┘
```
