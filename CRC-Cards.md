

<h1>CRC Cards</h1>

<h2>1. User (abstract class)</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows deviceID: String</td>
    <td>DeviceAuthService</td>
  </tr>
  <tr>
    <td>knows userID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows createdAt: Timestamp</td>
    <td></td>
  </tr>
  <tr>
    <td>provide base identity fields to subclass</td>
    <td>AppUser, Admin</td>
  </tr>
</table>

<h2>2. AppUser (extends User)</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows profile: UserProfile</td>
    <td>UserProfile</td>
  </tr>
  <tr>
    <td>knows history of registered events: History</td>
    <td>History</td>
  </tr>
  <tr>
    <td>knows notificationsEnabled: boolean</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>(initiate) joins WaitList of Event</td>
    <td>Registration, WaitList</td>
  </tr>
  <tr>
    <td>leave WaitList of Event</td>
    <td>Registration, WaitList</td>
  </tr>
  <tr>
    <td>accept Invitation (after selected)</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>decline Invitation (after selected)</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>create new Event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>delete hosting Event</td>
    <td>EventRepository, Event</td>
  </tr>
  <tr>
    <td>initiate LotteryDraw</td>
    <td>LotteryService</td>
  </tr>
  <tr>
    <td>delete account</td>
    <td>UserRepository</td>
  </tr>
</table>

<h2>3. Admin (extends User)</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>view all Events</td>
    <td>EventRepository</td>
  </tr>
  <tr>
    <td>remove Event (violating guideline)</td>
    <td>EventRepository, Event</td>
  </tr>
  <tr>
    <td>view all user profiles</td>
    <td>UserRepository</td>
  </tr>
  <tr>
    <td>remove user profile (violating guideline)</td>
    <td>UserRepository, AppUser</td>
  </tr>
  <tr>
    <td>view all uploaded posters</td>
    <td>PosterRepository</td>
  </tr>
  <tr>
    <td>remove poster (violating guideline)</td>
    <td>PosterRepository, EventPoster</td>
  </tr>
  <tr>
    <td>view all notifications</td>
    <td>NotificationLog</td>
  </tr>
</table>

<h2>4. UserProfile (owned by User)</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows displayName: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows email: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows phone: String (or int)</td>
    <td></td>
  </tr>
  <tr>
    <td>knows profilePhotoURL: String (Firebase URL)</td>
    <td></td>
  </tr>
  <tr>
    <td>knows preference: String</td>
    <td></td>
  </tr>
  <tr>
    <td>validate displayName and email (not empty)</td>
    <td>AppUser</td>
  </tr>
</table>

<h2>5. Event</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows userID of host: String</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>knows eventDate: Timestamp</td>
    <td></td>
  </tr>
  <tr>
    <td>knows event capacity: int</td>
    <td></td>
  </tr>
  <tr>
    <td>knows registrationOpenAt: Timestamp (date of posting)</td>
    <td></td>
  </tr>
  <tr>
    <td>knows registrationCloseAt: Timestamp (by default 1 week before eventDate)</td>
    <td></td>
  </tr>
  <tr>
    <td>knows invitationDeadline: Timestamp (by default 1 day before eventDate)</td>
    <td></td>
  </tr>
  <tr>
    <td>knows geolocationRequired: boolean (organizer can choose/toggle)</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>knows status: [DRAFT, OPEN, CLOSED, COMPLETED, CANCELLED]</td>
    <td></td>
  </tr>
  <tr>
    <td>knows eventPost: EventPost</td>
    <td>EventPost</td>
  </tr>
  <tr>
    <td>knows waitList: WaitList</td>
    <td>WaitList</td>
  </tr>
  <tr>
    <td>publish itself to Firestore and create QRCode</td>
    <td>EventRepository, QRCodeService</td>
  </tr>
  <tr>
    <td>update status</td>
    <td></td>
  </tr>
  <tr>
    <td>initiate lottery draw (automatically at registrationCloseAt; LotteryService does the drawing)</td>
    <td>LotteryService</td>
  </tr>
  <tr>
    <td>initiate notifications to all entrants when Event status updates (Notification does the sending)</td>
    <td>Notification</td>
  </tr>
</table>

<h2>6. EventPost</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows title: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows description: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows location: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows eventDate: List&lt;Timestamp&gt;</td>
    <td></td>
  </tr>
  <tr>
    <td>knows price: Double</td>
    <td></td>
  </tr>
  <tr>
    <td>knows poster: EventPoster</td>
    <td>EventPoster</td>
  </tr>
  <tr>
    <td>knows qrCode: QRCode</td>
    <td>QRCode</td>
  </tr>
  <tr>
    <td>displays Event details</td>
    <td>Event, AppUser</td>
  </tr>
</table>

<h2>7. EventPoster</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows posterID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows imageURL: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows uploadedAt: Timestamp</td>
    <td></td>
  </tr>
  <tr>
    <td>knows uploadedBy: String (userID of organizer)</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>provide imageURL for display</td>
    <td>EventPost</td>
  </tr>
  <tr>
    <td>update/change imageURL (by host/organizer) without changing eventID</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>provide image data to PosterRepository (admin can view)</td>
    <td>PosterRepository</td>
  </tr>
</table>

<h2>8. QRCode</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows qrCodeID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows linkURL: String (link to Event page/detail)</td>
    <td></td>
  </tr>
  <tr>
    <td>knows generatedAt: Timestamp</td>
    <td></td>
  </tr>
</table>

<h2>9. QRCodeService</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>generate unique QRCode</td>
    <td>Event, QRCode, EventRepository</td>
  </tr>
  <tr>
    <td>decode/extract QRCode to get linkURL (link to Event page/detail)</td>
    <td>QRCode, Event</td>
  </tr>
</table>

<h2>10. Registration</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows registrationID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows userID: String</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows registeredAt: Timestamp</td>
    <td></td>
  </tr>
  <tr>
    <td>knows geolocation: GeolocationRecord (only if organizer requires geolocation)</td>
    <td>GeolocationRecord</td>
  </tr>
  <tr>
    <td>knows status: [WAITING, ENROLLED, CANCELLED]</td>
    <td></td>
  </tr>
  <tr>
    <td>update status</td>
    <td></td>
  </tr>
</table>

<h2>11. WaitList</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows entrant records: List&lt;Registration&gt;</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>knows limitWaitList: int</td>
    <td></td>
  </tr>
  <tr>
    <td>add entrants to WaitList when joined</td>
    <td>AppUser, Registration</td>
  </tr>
  <tr>
    <td>remove/update when entrant leaves</td>
    <td>AppUser, Registration</td>
  </tr>
  <tr>
    <td>return list status of registration: [WAITING, ENROLLED]</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>returns number of entrants in WaitList: int</td>
    <td></td>
  </tr>
</table>

<h2>12. Invitation (sent to Users who were drawn)</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows invitationID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows registrationID: String</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>knows userID: String</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows status: [PENDING, ACCEPTED, DECLINED, EXPIRED]</td>
    <td></td>
  </tr>
  <tr>
    <td>knows sentAt: Timestamp (same as registrationCloseAt)</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows expiresAt: Timestamp (1 day before Event date)</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>record/update entrant's response (accept or decline)</td>
    <td>AppUser, Registration</td>
  </tr>
  <tr>
    <td>initiate (re)draw when entrant declines invitation</td>
    <td>LotteryService, Event</td>
  </tr>
  <tr>
    <td>initiate Notification to entrants when Invitation is sent and expired</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>provide invitation data for the organizer to view</td>
    <td>InvitationRepository</td>
  </tr>
</table>

<h2>13. InvitationRepository</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows list of Invitations: List&lt;Invitation&gt;</td>
    <td>Invitation</td>
  </tr>
</table>

<h2>14. LotteryService</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>draws (automatically when registration closes) N number of entrants from WaitList</td>
    <td>Event, WaitList, Registration</td>
  </tr>
  <tr>
    <td>initiate create Invitation</td>
    <td>Invitation</td>
  </tr>
</table>

<h2>15. Notification</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows notificationID: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows userID (recipient): String</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>knows userID (sender): String</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows message: String</td>
    <td></td>
  </tr>
  <tr>
    <td>knows sentAt: Timestamp</td>
    <td></td>
  </tr>
  <tr>
    <td>provide notification data to NotificationLog</td>
    <td>NotificationLog</td>
  </tr>
</table>

<h2>16. NotificationLog</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows notificationID: String</td>
    <td>Notification</td>
  </tr>
</table>

<h2>17. GeolocationRecord</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows userID: String</td>
    <td>AppUser, Registration</td>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event, Registration</td>
  </tr>
  <tr>
    <td>knows geolocationRequired: boolean</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>knows geolocation: String</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>knows capturedAt: Timestamp</td>
    <td>Registration</td>
  </tr>
</table>

<h2>18. UserHistory (Hosted or Participated)</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows userID: String</td>
    <td>AppUser</td>
  </tr>
  <tr>
    <td>knows eventID: String</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>knows hosted or participated</td>
    <td>Event, WaitList</td>
  </tr>
  <tr>
    <td>knows event title: String</td>
    <td>Event</td>
  </tr>
</table>

<h2>19. UserRepository</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows list of users: List&lt;UserProfile&gt; (for admin to view)</td>
    <td>AppUser, UserProfile</td>
  </tr>
  <tr>
    <td>return UserProfile by userID</td>
    <td>AppUser, UserProfile</td>
  </tr>
  <tr>
    <td>delete user when violating policy (by admin)</td>
    <td>AppUser, Admin</td>
  </tr>
</table>

<h2>20. EventRepository</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows list of Events: List&lt;Event&gt;</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>return Event by eventID</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>remove event when violating policy (by admin)</td>
    <td>Event, Admin</td>
  </tr>
</table>

<h2>21. PosterRepository</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>knows list of event posters: List&lt;EventPoster&gt;</td>
    <td>EventPost, EventPoster</td>
  </tr>
  <tr>
    <td>return EventPoster by posterID</td>
    <td>EventPost, EventPoster</td>
  </tr>
  <tr>
    <td>remove poster when violating policy (by admin)</td>
    <td>EventPoster, Admin</td>
  </tr>
</table>

</body>
</html>