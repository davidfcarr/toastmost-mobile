# Toastmost Mobile Performance Optimization - Test Plan

## Test Environment Setup

### Prerequisites
- Toastmost mobile app updated to latest version
- WordPress site with rsvpmaker-for-toastmasters plugin updated
- Network monitoring tools (Chrome DevTools / React Native Debugger)
- Multiple club meetings scheduled (at least 4 for full testing)

## Test Cases

### TC-1: Initial App Load - Lightweight Mode
**Objective:** Verify app loads quickly on startup
**Steps:**
1. Close app completely
2. Clear app cache
3. Launch app
4. Observe load time and UI responsiveness
5. Check network tab to verify lightweight endpoint is called

**Expected Results:**
- App loads in under 500ms
- Meeting dates/titles appear immediately
- Network request size ~2-5 KB
- No lag or freezing during load

**Acceptance Criteria:**
- Load time < 500ms
- UI becomes interactive within 500ms
- No visible spinning loaders for initial meeting list

---

### TC-2: Lazy Loading - Single Meeting
**Objective:** Verify detailed agenda loads when user views a meeting
**Steps:**
1. After app startup (from TC-1)
2. Tap on the first meeting
3. Observe network activity
4. Verify agenda details appear
5. Switch to Voting screen and back

**Expected Results:**
- Detailed agenda loads in background
- UI shows meeting but roles/details may be loading
- Network request for detailed data initiated
- Data populates as it arrives

**Acceptance Criteria:**
- Detailed data fetched only once per meeting per session
- No redundant API calls for same meeting
- Meeting switch time < 200ms

---

### TC-3: Lazy Loading - Multiple Meetings
**Objective:** Verify efficient loading when switching between multiple meetings
**Steps:**
1. Start with app loaded (from TC-1)
2. Click meeting #1
3. Observe loading
4. Click meeting #2
5. Observe loading
6. Click meeting #3
7. Click meeting #1 again (should use cached data)
8. Monitor network requests

**Expected Results:**
- Each new meeting triggers one API call
- Meeting #1 on second tap uses cached data
- No duplicate requests for same post_id

**Acceptance Criteria:**
- Total API calls = 3 (one per unique meeting)
- Meeting switch back to cached meeting < 100ms
- Network tab shows no duplicate requests

---

### TC-4: Screen Switching - Agenda to Voting
**Objective:** Verify fast switching between app screens
**Steps:**
1. Load app with lightweight mode
2. Navigate to Voting screen
3. Measure load time
4. Return to Agenda screen
5. Switch to Voting again
6. Monitor for complete data load

**Expected Results:**
- First Voting screen load fetches ballot data only
- Switching between screens is smooth
- No reloading of previously fetched data
- Data persists across screen switches

**Acceptance Criteria:**
- Voting screen loads within 1 second
- No visible lag when switching screens
- Ballot data and agenda data don't interfere

---

### TC-5: Slow Network Simulation
**Objective:** Verify app remains usable on slow connections (3G)
**Steps:**
1. Enable Chrome DevTools throttling (3G or similar)
2. Restart app
3. Observe initial load time
4. Wait for detailed data to load
5. Switch between meetings
6. Monitor UI responsiveness

**Expected Results:**
- Initial load still fast (meeting list appears quickly)
- Detailed data loads in background without blocking UI
- App remains responsive throughout
- Proper loading indicators shown

**Acceptance Criteria:**
- UI interactive within 1 second (even on 3G)
- No unresponsive script errors
- Meeting list visible before detailed data

---

### TC-6: Network Interruption
**Objective:** Verify graceful handling of network failures
**Steps:**
1. Load app normally
2. Disable network connectivity
3. Try to view meeting details
4. Re-enable network
5. Retry loading details
6. Observe recovery

**Expected Results:**
- Appropriate error message displayed
- App doesn't crash
- User can retry after network restored
- Previously loaded data remains available

**Acceptance Criteria:**
- Clear error message to user
- Retry button/mechanism available
- No unhandled promise rejections in console

---

### TC-7: Memory Usage
**Objective:** Verify efficient memory usage with lazy loading
**Steps:**
1. Open React Native Debugger or DevTools
2. Load app
3. Monitor memory usage
4. Switch between 4 meetings
5. Close meeting details
6. Verify memory cleanup

**Expected Results:**
- Initial memory usage lower than before
- Memory grows as meetings are opened
- Minimal memory leaks when switching meetings

**Acceptance Criteria:**
- Initial memory < 50 MB
- Memory growth < 2 MB per additional meeting
- No significant memory leaks after 10 screen switches

---

### TC-8: Backward Compatibility
**Objective:** Verify old app versions still work
**Steps:**
1. Use old app version (before lazy loading)
2. Launch app
3. Verify it loads successfully
4. Check that full data is returned (old endpoint)
5. Verify all features work

**Expected Results:**
- Old app versions still functional
- API endpoint returns full data as before
- No errors or failures

**Acceptance Criteria:**
- Zero backward compatibility issues
- Server properly detects old vs new app versions
- Graceful handling of version differences

---

### TC-9: Cache Invalidation
**Objective:** Verify that stale data is properly refreshed
**Steps:**
1. Load app and view meeting #1
2. Have meeting #1 updated on server (role assignment)
3. Force app refresh or wait for auto-refresh
4. Reload meeting #1 details
5. Verify updated data appears

**Expected Results:**
- Updated meeting details appear after refresh
- Proper cache invalidation on updates
- User sees latest information

**Acceptance Criteria:**
- Server updates reflected in app within refresh interval
- No persistent display of stale data
- Clear indication when data is being refreshed

---

### TC-10: Cross-Domain Clubs
**Objective:** Verify lazy loading works with multi-club scenarios
**Steps:**
1. Add multiple clubs from different domains
2. Switch clubs in app
3. Load different club's meetings
4. Verify lazy loading works for each club
5. Switch back and forth

**Expected Results:**
- Each club loads its own meetings
- No mixing of club data
- Lazy loading works independently per club

**Acceptance Criteria:**
- Club data properly isolated
- No cross-domain data leakage
- Switching clubs smooth and responsive

---

## Performance Benchmarks

### Expected Metrics

| Metric | Target | Current (Baseline) |
|--------|--------|-------------------|
| Initial Load Time | < 500ms | 2-5s |
| Lightweight Response Size | 2-5 KB | N/A (new) |
| Full Agenda Response Size | 50-150 KB | 100-200 KB |
| Meeting Detail Load | < 1s | N/A (new) |
| Screen Switch Time | < 200ms | 500ms+ |
| Memory Usage (Initial) | < 50 MB | 60-80 MB |

### Measurement Tools
- Chrome DevTools Network tab (response time, size)
- Chrome DevTools Performance tab (CPU time)
- React Native Debugger (memory usage)
- Custom timing logs in app code

---

## Regression Testing

### Critical Paths to Test
1. **User Role Assignment** - Verify role updates still work
2. **Voting** - Ensure voting functionality works with lazy-loaded agenda
3. **Speaker Details** - Confirm speaker information loads correctly
4. **Member List** - Verify member list displays properly
5. **Translations** - Ensure translation system still works
6. **Email Features** - Test email agenda functionality

---

## Bug Report Template

For any issues found during testing:

```
Title: [Brief description]

Environment:
- App Version: [version number]
- OS: Android/iOS
- Network: WiFi/3G/4G
- Club: [club name]

Steps to Reproduce:
1. [First step]
2. [Second step]
3. [Expected vs Actual result]

Logs/Screenshots: [Attach if available]
```

---

## Sign-Off Criteria

All tests must pass before releasing to production:
- [ ] All 10 test cases pass
- [ ] No critical regressions
- [ ] Performance benchmarks met
- [ ] User acceptance testing completed
- [ ] Team lead approval
