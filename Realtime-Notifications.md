# Realtime Notifications

DevMatch uses InsForge Realtime to deliver live match notifications when compatible developers join the platform.

## How It Works

### Database Trigger

When a new user is inserted into the `users` table, a PostgreSQL trigger automatically:

1. Fetches the new user's skills
2. Compares with all existing users
3. Calculates shared skill count
4. If 2+ skills match, publishes a notification

```sql
-- Trigger function
CREATE OR REPLACE FUNCTION notify_new_user_match()
RETURNS TRIGGER AS $$
DECLARE
    existing_user RECORD;
    shared_skill_count INTEGER;
BEGIN
    -- For each existing user
    FOR existing_user IN SELECT u.id FROM users u WHERE u.id != NEW.id
    LOOP
        -- Count shared skills
        SELECT COUNT(*) INTO shared_skill_count
        FROM skills s1
        JOIN skills s2 ON s1.skill_name = s2.skill_name
        WHERE s1.user_id = existing_user.id 
          AND s2.user_id = NEW.id;
        
        -- Notify if 2+ skills match
        IF shared_skill_count >= 2 THEN
            PERFORM realtime.publish(
                'matches:user:' || existing_user.id::text,
                'new_match',
                jsonb_build_object(
                    'newUserId', NEW.id,
                    'newUserName', NEW.name,
                    'sharedSkillCount', shared_skill_count,
                    'message', NEW.name || ' just joined!'
                )
            );
        END IF;
    END LOOP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Channel Patterns

| Pattern | Purpose |
|---------|---------|
| `matches:user:%` | User-specific match notifications |
| `activity:global` | Platform-wide activity feed |

### Frontend Implementation

The [`useRealtime`](https://github.com/Dani-DEV28/DevMatch/blob/main/src/hooks/useRealtime.ts) hook manages WebSocket connections:

```typescript
const { 
  isConnected,
  matchNotification,
  activityNotification 
} = useRealtime(userId);
```

The [`RealtimeToast`](https://github.com/Dani-DEV28/DevMatch/blob/main/src/components/RealtimeToast.tsx) component displays notifications:

- **Match notifications**: Shows avatar, name, shared skill count, location
- **Activity notifications**: Shows global platform activity
- Auto-dismisses after 5-8 seconds
- Click to view the new user's profile

### Connection Status

A small indicator in the bottom-right corner shows:
- 🟢 **Live** — Connected to WebSocket
- 🔴 **Offline** — Disconnected

## Testing

To test realtime notifications:

1. Open DevMatch in two browsers
2. Sign in as User A in Browser 1
3. Sign in as User B in Browser 2 (with overlapping skills)
4. User A should see a toast: *"User B just joined and shares X skills with you!"*

## Security

- RLS is disabled by default for channels (open access)
- Messages include server-enforced metadata (timestamp, sender type)
- WebSocket connections require valid session
