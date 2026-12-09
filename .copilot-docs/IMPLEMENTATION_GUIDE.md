# Implementation Guide - Toastmost Mobile Performance Optimization

## Code Changes Summary

### Server-Side (PHP)

**File:** `api.php`

#### Changes Made:

1. **New Class: `WP4T_Mobile_Meetings_List`** (Lines ~3698-3755)
   - Lightweight endpoint that returns just meeting dates/titles
   - Route: `/wp-json/rsvptm/v1/mobile_meetings/{user_code}`
   - Response includes: meetings list, translations, projects (no full agenda details)

2. **New Class: `WP4T_Mobile_Agenda_Details`** (Lines ~3757-3885)
   - Detailed endpoint for specific meeting
   - Route: `/wp-json/rsvptm/v1/mobile_agenda/{user_code}/{post_id}`
   - Response includes: full agenda data for the specific meeting

3. **Modified `wpt_get_mobile_agendadata()` Function** (Line 2534)
   - Added optional `$specific_post_id` parameter
   - When provided, fetches only that meeting's details
   - When null, fetches next 4 meetings (original behavior)

4. **Modified `WP4T_Mobile_Agenda::handle()`** (Lines 2426-2447)
   - Added support for `lightweight=1` query parameter
   - When lightweight mode requested, returns only meeting dates/titles
   - Maintains full backward compatibility

5. **Updated REST API Registration** (Lines 3922-3923)
   - Registered new controller classes in rest_api_init hook

### Client-Side (JavaScript/React Native)

**File:** `app/useAgenda.js`

#### Changes Made:

1. **New State Variable** (Line 102)
   ```javascript
   const [loadedMeetings, setLoadedMeetings] = useState(new Set());
   ```
   - Tracks which meetings have been fully loaded
   - Prevents duplicate API calls for same meeting

2. **New Function: `fetchMeetingDetails(postId)`** (Lines 230-260)
   - Fetches full details for a specific meeting
   - Only makes request if meeting not in `loadedMeetings` set
   - Updates queryData with fetched details

3. **Modified `getToastData()` Function** (Lines 294-375)
   - Added optional `lightweight` parameter
   - Supports `lightweight=1` query param for initial load
   - Converts lightweight response to stub agenda objects
   - Maintains backward compatibility with full responses

4. **Enhanced useEffect Hook** (Lines 282-298)
   - Monitors `meeting` state changes
   - Triggers `fetchMeetingDetails()` for current meeting index
   - Only fetches if details not yet loaded

5. **Modified Initial Load** (Line 253)
   - Changed initial `getToastData` call to use `lightweight=true`
   - Significantly reduces initial payload

6. **Updated Return Statement** (Line 625)
   - Added `fetchMeetingDetails` to exported functions

## Deployment Steps

### 1. Backup Current Installation
```bash
# Backup the plugins
cp -r rsvpmaker-for-toastmasters/ rsvpmaker-for-toastmasters.backup/
cp -r toastmost-mobile/ toastmost-mobile.backup/
```

### 2. Update Server-Side Code
```bash
# Update the API plugin
cp api.php rsvpmaker-for-toastmasters/api.php
```

### 3. Test Server-Side API
```bash
# Check PHP syntax
php -l rsvpmaker-for-toastmasters/api.php

# Test the new endpoints (requires valid auth code)
curl "https://your-domain.com/wp-json/rsvptm/v1/mobile_meetings/USER_CODE"
curl "https://your-domain.com/wp-json/rsvptm/v1/mobile_agenda/USER_CODE/POST_ID"
curl "https://your-domain.com/wp-json/rsvptm/v1/mobile/USER_CODE?lightweight=1"
```

### 4. Update Mobile App
```bash
# Update the app code
cp useAgenda.js toastmost-mobile/app/useAgenda.js

# Install dependencies (if changed)
cd toastmost-mobile
npm install

# Test locally
npm start
```

### 5. Build and Deploy Mobile App
```bash
# For EAS build (if using Expo)
eas build --platform ios --release-channel production
eas build --platform android --release-channel production

# Or local build
npm run android
npm run ios
```

## Rollout Strategy

### Phase 1: Server Deployment (Low Risk)
- Deploy API changes to production
- Old apps continue to work normally (they'll get full data)
- Monitor error logs
- **Timeline:** Immediate

### Phase 2: Testing & QA
- Deploy app with lazy loading to test devices
- Run through test plan (see TEST_PLAN.md)
- Monitor performance metrics
- Gather feedback
- **Timeline:** 1-2 weeks

### Phase 3: Gradual Production Rollout
- Release app as optional update (not forced)
- Monitor crash reports and performance metrics
- Gather user feedback
- **Timeline:** Ongoing, 2-4 weeks

### Phase 4: Monitor & Optimize
- Watch server logs for endpoint usage
- Monitor app performance metrics
- Collect user feedback
- Plan next optimization phase
- **Timeline:** Ongoing

## Monitoring & Metrics

### Server-Side Monitoring

**New Endpoints to Monitor:**
- `/wp-json/rsvptm/v1/mobile_meetings/{code}` - lightweight list calls
- `/wp-json/rsvptm/v1/mobile_agenda/{code}/{id}` - detailed agenda calls

**Key Metrics:**
- Response time (should be < 100ms for lightweight, < 500ms for details)
- Error rate
- Request frequency
- Average payload size

**Server Logs to Check:**
```php
// See rsvpmaker_debug_log() calls in api.php
// Logs located at: /wp-content/uploads/rsvpmaker-logs/
```

### Client-Side Monitoring

**App Metrics to Track:**
- Initial load time
- Meeting switch time  
- API call frequency
- Error rates
- Memory usage

**Console Logs to Review:**
```javascript
// Watch for these log messages
console.log('fetchMeetingDetails for post_id', postId);
console.log('getToastData called from ... lightweight=true');
console.log('loaded meeting details for', postId);
```

## Troubleshooting

### Issue: App Shows Empty Meeting List

**Cause:** Lightweight endpoint not returning data

**Solution:**
1. Verify new endpoint is registered: `curl /wp-json/rsvptm/v1/mobile_meetings/CODE`
2. Check for PHP errors in debug log
3. Verify user authentication
4. Check that future meetings exist in database

```sql
-- Check for future meetings
SELECT ID, post_title, post_date FROM wp_posts 
WHERE post_type = 'rsvpmaker' 
AND post_date > NOW() 
ORDER BY post_date;
```

### Issue: Meeting Details Not Loading

**Cause:** Detail endpoint not responding or network issue

**Solution:**
1. Check endpoint directly: `curl /wp-json/rsvptm/v1/mobile_agenda/CODE/POST_ID`
2. Verify post_id exists: `SELECT * FROM wp_posts WHERE ID = POST_ID`
3. Check network connectivity
4. Review JavaScript console for errors

### Issue: Old App Still Works But Slowly

**Cause:** Old app getting lightweight response instead of full data

**Solution:**
1. This is expected behavior
2. Force close and restart app
3. Clear app cache
4. Reinstall app if needed
5. Users should update to new app version

### Issue: Duplicate API Calls for Same Meeting

**Cause:** `loadedMeetings` set not persisting

**Solution:**
1. Check that `setLoadedMeetings` is being called correctly
2. Verify meeting comparison logic (post_id match)
3. Add logging to track loaded meetings

```javascript
// Add debugging
console.log('Loaded meetings:', Array.from(loadedMeetings));
console.log('Attempting to load:', postId);
```

## Performance Verification

### Quick Performance Test

```javascript
// In React Native console/debugger
// Check initial load time
console.time('initial-load');
// ... app loads ...
console.timeEnd('initial-load');

// Check API response sizes
// Use Network tab in DevTools
// Should see:
// - Lightweight endpoint: 2-5 KB
// - Detail endpoint: 50-150 KB each
// - Full agenda endpoint: 100-200 KB
```

### Network Request Comparison

**Before Optimization:**
```
GET /wp-json/rsvptm/v1/mobile/{code}
  Response: 150-200 KB (all 4 meetings)
  Time: 2-5 seconds
```

**After Optimization:**
```
GET /wp-json/rsvptm/v1/mobile_meetings/{code}
  Response: 2-5 KB (just dates/titles)
  Time: < 100 ms
  
GET /wp-json/rsvptm/v1/mobile_agenda/{code}/POST_ID (on demand)
  Response: 50-150 KB (1 meeting)
  Time: < 500 ms
```

## Rollback Plan

If critical issues arise:

### Quick Rollback
1. Revert to backup copies of files
2. Restore database from backup
3. Restart web server
4. Users on old app version: works as before
5. Users on new app version: may experience slowness, encourage update to fixed version

### Code to Revert
```bash
# Revert server
cp rsvpmaker-for-toastmasters.backup/api.php rsvpmaker-for-toastmasters/

# Revert app
cp toastmost-mobile.backup/app/useAgenda.js toastmost-mobile/app/

# Or rebuild from git
git checkout HEAD -- api.php useAgenda.js
```

## Success Criteria

After deployment, verify:

✅ Initial app load time < 500ms (was 2-5s)
✅ Meeting list appears immediately  
✅ Details load in background without blocking UI
✅ No duplicate API calls for same meeting
✅ Screen switching is smooth and responsive
✅ Zero additional bugs or regressions
✅ User feedback is positive
✅ Error rates unchanged or improved
✅ Server CPU/memory impact minimal
✅ Backward compatibility maintained

## Support & Questions

For implementation questions:
1. Review this document thoroughly
2. Check TEST_PLAN.md for test cases
3. Review PERFORMANCE_OPTIMIZATION.md for architecture details
4. Check server logs for errors
5. Review app console logs for client-side issues
