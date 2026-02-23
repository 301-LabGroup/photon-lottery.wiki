<h2>Entrant</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Join event waiting list</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Leave event waiting list</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Accept invitation to register</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Decline invitation to register</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Receive and edit lottery result notifications</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>View event and waiting list details</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>View personal registration status</td>
    <td>Registration</td>
  </tr>
</table>


<h2>Admin</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Remove an event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Remove user profiles</td>
    <td>Entrant, Organizer</td>
  </tr>
  <tr>
    <td>Accept invitation to register</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Remove Images</td>
    <td>Image</td>
  </tr>
  <tr>
    <td>Browse event details</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Browse user profiles</td>
    <td>Entrant, Organizer</td>
  </tr>
  <tr>
    <td>Review logs of all notifications</td>
    <td>Notification</td>
  </tr>
</table>


<h2>Organizer</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Create a new event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Set registration period and capacity</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Upload or update event poster</td>
    <td>Image</td>
  </tr>
  <tr>
    <td>View waiting list of an event</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Request lottery draws</td>
    <td>LotteryService</td>
  </tr>
  <tr>
    <td>Request notification to selected entrants</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Select replacement if entrant declines</td>
    <td>LotteryService</td>
  </tr>
  <tr>
    <td>View final, enrolled entrants</td>
    <td>Registration</td>
  </tr>
</table>


<h2>Event</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Add entrant to waiting list</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Remove entrant from waiting list</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Maintain list of registrations</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Initiate and coordinate lottery process</td>
    <td>LotteryService</td>
  </tr>
  <tr>
    <td>Request notification service to notify entrants of results</td>
    <td>Notification</td>
  </tr>
  <tr>
    <td>Attach/update poster</td>
    <td>Image</td>
  </tr>
  <tr>
    <td>Provide registration status information</td>
    <td>Registration</td>
  </tr>
</table>


<h2>Registration</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Link entrant to event</td>
    <td>Entrant, Event</td>
  </tr>
  <tr>
    <td>Maintain participation status for entrant</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Update status when selected</td>
    <td>LotteryService</td>
  </tr>
  <tr>
    <td>Update status when entrant responds</td>
    <td>Entrant</td>
  </tr>
  <tr>
    <td>Provide registration data for notifications</td>
    <td>Notification</td>
  </tr>
</table>


<h2>LotteryService</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Select random registrations from waiting list</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Enforce event capacity selection</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Update registration status after selection (Waiting, selected, accepted, declined, cancelled)</td>
    <td>Registration</td>
  </tr>
  <tr>
    <td>Select replacement if entrant declines</td>
    <td>Registration</td>
  </tr>
</table>


<h2>Notification</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Send status notifications (Waiting, selected, accepted, declined, cancelled)</td>
    <td>Entrant</td>
  </tr>
  <tr>
    <td>Send broadcast message to entrants</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Provide notification logs for admin review</td>
    <td>Admin</td>
  </tr>
</table>


<h2>EventPoster</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Attach poster to event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Update poster for event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Provide image date for admin review</td>
    <td>Admin</td>
  </tr>
</table>


<h2>QRCodeService</h2>
<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>Generate unique QR code for event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Resolved scanned QR code for event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Provide event information from QR scan</td>
    <td>Event</td>
  </tr>
</table>