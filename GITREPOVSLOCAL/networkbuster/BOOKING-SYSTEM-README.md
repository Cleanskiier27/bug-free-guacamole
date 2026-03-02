# 📅 NetworkBuster Booking System

## Overview

The NetworkBuster Booking System allows users to reserve USB devices for OS flashing operations, preventing conflicts and providing an organized workflow for shared device environments.

## Features

### 1. User Management
- **User Registration**: Create new user accounts with username and email
- **User Login/Logout**: Secure authentication system
- **User Roles**: Support for admin, user, and guest roles
- **User Profiles**: View user information and booking history

### 2. Device Booking
- **Create Bookings**: Reserve a device with specific OS and time slot
- **View Bookings**: See your bookings and all bookings (with permissions)
- **Booking Status**: Track booking states (pending, active, completed, cancelled)
- **Duration Control**: Set booking duration from 15 to 480 minutes
- **Notes**: Add optional notes to bookings

### 3. Conflict Management
- **Conflict Detection**: Prevents double-booking of devices
- **Booking Validation**: Checks availability before creating bookings
- **Visual Status**: Color-coded status indicators (🟢 available, 🟡 booked, 🔴 active)

### 4. Automation
- **Auto-Start**: Pending bookings become active at scheduled time
- **Auto-Complete**: Active bookings complete when time expires
- **Notifications**: User notifications for booking events
- **Activity Logging**: All actions logged in activity feed

### 5. Data Persistence
- **LocalStorage**: All bookings and users saved locally
- **Export/Import**: Export bookings to JSON and import from file
- **History**: Completed bookings archived in history

## User Interface

### Booking Modal Tabs

1. **Create Booking**
   - Login/signup form (if not logged in)
   - Device selection dropdown
   - OS selection dropdown
   - Start time picker (datetime-local)
   - Duration input (minutes)
   - Notes textarea
   - Create button

2. **My Bookings**
   - List of current user's bookings
   - Booking cards with status colors
   - Actions: Start Now, Cancel, Complete
   - Shows device, OS, time, duration, notes

3. **All Bookings**
   - List of all bookings in system
   - Visible to all users
   - Admin can cancel any booking
   - Users can cancel their own bookings

4. **Users**
   - Grid of all registered users
   - User avatars with initials
   - Username, email, role display
   - Booking count per user

## Usage Guide

### For Users

1. **Creating Your First Booking**
   ```
   1. Click "📅 Booking System" button in footer
   2. Sign up with username and email
   3. Select device from dropdown
   4. Select OS from dropdown
   5. Choose start time
   6. Set duration (default: 30 min)
   7. Add optional notes
   8. Click "Create Booking"
   ```

2. **Starting a Booking**
   ```
   1. Go to "My Bookings" tab
   2. Find your pending booking
   3. Click "Start Now" button
   4. Device and OS will be auto-selected
   5. Click "⚡ Flash Device" to begin
   ```

3. **Cancelling a Booking**
   ```
   1. Go to "My Bookings" tab
   2. Find booking to cancel
   3. Click "Cancel" button
   4. Booking status changes to cancelled
   ```

### For Administrators

1. **Managing Users**
   ```
   - View all users in "Users" tab
   - See user roles and booking counts
   - Monitor user activity
   ```

2. **Managing Bookings**
   ```
   - View all bookings in "All Bookings" tab
   - Cancel any booking if needed
   - Monitor booking conflicts
   - Export booking data for reports
   ```

## API Reference

### State Management

```javascript
appState.bookings = {
    users: [],              // Array of user objects
    currentUser: null,      // Currently logged in user
    deviceBookings: [],     // Active bookings
    bookingHistory: [],     // Completed bookings
    enabled: false          // Booking system status
}
```

### Core Functions

#### User Functions
- `createUser(username, email, role)` - Create new user
- `loginUser(username)` - Login existing user
- `logoutUser()` - Logout current user

#### Booking Functions
- `createBooking(deviceId, osId, startTime, duration, notes)` - Create new booking
- `startBooking(bookingId)` - Start a pending booking
- `completeBooking(bookingId)` - Complete an active booking
- `cancelBooking(bookingId)` - Cancel a booking

#### Query Functions
- `getUserBookings(userId)` - Get bookings for specific user
- `getDeviceBookings(deviceId)` - Get bookings for specific device
- `getUpcomingBookings()` - Get all future bookings
- `getActiveBookings()` - Get all active bookings

#### Utility Functions
- `checkBookingConflict(deviceId, startTime, duration)` - Check for conflicts
- `exportBookings()` - Export bookings to JSON file
- `importBookings(file)` - Import bookings from JSON file

### Booking Object Structure

```javascript
{
    id: "1234567890",                    // Unique booking ID
    userId: "user123",                   // User ID
    user: { /* user object */ },         // User details
    deviceId: "device1",                 // Device ID
    device: { /* device object */ },     // Device details
    osId: "ubuntu-24",                   // OS ID
    os: { /* os object */ },             // OS details
    startTime: "2025-12-12T10:00:00Z",  // ISO datetime
    endTime: "2025-12-12T10:30:00Z",    // ISO datetime
    duration: 30,                        // Minutes
    status: "pending",                   // Status enum
    notes: "Test booking",               // Optional notes
    created: "2025-12-12T09:00:00Z"     // Creation time
}
```

### Booking Status States

- `pending` - Booking scheduled for future
- `active` - Booking currently in progress
- `completed` - Booking finished successfully
- `cancelled` - Booking was cancelled

## Storage

### LocalStorage Keys

- `networkbuster_bookings` - Contains bookings and history
- `networkbuster_users` - Contains user accounts

### Data Format

```json
{
    "bookings": [],
    "history": [],
    "enabled": true
}
```

## Integration

The booking system integrates with:

1. **Device Selection**: Auto-selects device when booking starts
2. **OS Selection**: Auto-selects OS when booking starts
3. **Flash Process**: Ready to flash immediately after starting booking
4. **Agent Mode**: Can be used alongside agent mode for automation
5. **Activity Log**: All booking actions logged to activity feed

## Best Practices

1. **Booking Duration**
   - Allow buffer time for setup
   - Consider device size when estimating duration
   - Large OS images may need 60+ minutes

2. **Conflict Avoidance**
   - Check "All Bookings" before scheduling
   - Book in advance for busy periods
   - Cancel unused bookings promptly

3. **User Management**
   - Use meaningful usernames
   - Keep email addresses current for notifications
   - Admins should monitor booking patterns

4. **Data Management**
   - Export bookings regularly for backup
   - Clear old history periodically
   - Import bookings when setting up new instances

## Troubleshooting

### Common Issues

1. **Cannot Create Booking**
   - Ensure you're logged in
   - Check for device conflicts
   - Verify start time is in future

2. **Booking Not Starting**
   - Refresh page to sync time
   - Check booking status
   - Ensure device is connected

3. **Data Not Persisting**
   - Check browser localStorage enabled
   - Verify not in private/incognito mode
   - Clear cache if data corrupted

## Future Enhancements

Potential features for future versions:

- Email notifications for booking reminders
- Calendar view for bookings
- Recurring bookings
- Booking templates
- Team/department booking groups
- Resource quotas per user
- Booking priority levels
- Integration with external calendar systems

## Support

For issues or questions:
1. Check console for error messages
2. Verify localStorage is accessible
3. Test with booking test page
4. Review activity log for details

---

**Version**: 1.0.0  
**Last Updated**: December 2025  
**Status**: Production Ready ✅
