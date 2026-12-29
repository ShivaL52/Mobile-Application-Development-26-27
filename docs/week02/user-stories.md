# RoomPaau – Week 2: User Stories

**Date:** 29 December 2026
**Primary persona:** Jharna Thapa (a shortened version of a real interviewee's name, used for privacy; see `persona-stress-test.md`)
**User context:** Jharna is a Nepali student looking for a single room in Woking. She searches on her mobile phone, mostly in the morning and during the daytime. Her budget is about £450–£475 per month.
**Format (Week 2 slides):** As [persona], I want [need], so that [benefit]. Each story has testable acceptance criteria.

---

## Must have (8 stories)

### M1 – Create an account with a role
As Jharna, I want to create an account as a room seeker, so that I only see the options that are meant for me.

**Acceptance criteria:**
- A user can register, log in and log out.
- At registration, the user chooses one role: room seeker or room provider.
- A room seeker cannot see the "Add room" option.
- A room provider can see and use "Add room".

### M2 – Find rooms by location and budget
As Jharna, I want to find rooms in the area where I want to live and within my budget, so that I only spend time on rooms I can afford.

**Acceptance criteria:**
- The user can enter a location (e.g. "Woking") and a minimum and maximum monthly rent.
- With "Woking" and £450–£475, only rooms in Woking with a rent from £450 to £475 appear.
- A room in Woking at £500 does not appear.
- Each result shows a photo, room type, location, monthly rent, available date and availability status.
- The user can change or clear the location and rent range.
- If nothing matches, the message "No rooms found. Try changing your search." appears.

### M3 – See the full room details and all costs
As Jharna, I want to see all the important details and costs of a room before I contact anyone, so that I am not surprised by extra charges later.

**Acceptance criteria:**
- The details page shows the description, photos, rent per month and per week, deposit, and whether bills are included or not.
- The deposit is calculated by the app as 5 weeks' rent and cannot be typed in by the provider. Example: rent of £610 per month shows a deposit of £703.85 (£610 × 12 ÷ 52 × 5).
- Any other upfront charges entered by the provider are listed with their amounts.
- A safety message, "Never pay before viewing the room", is always shown.

### M4 – Know whether a room is really available
As Jharna, I want to know whether a room is still available before I contact the provider, so that I do not waste time on rooms that are already booked.

**Acceptance criteria:**
- Every listing shows one status: Available, Reserved or Booked.
- Booked rooms do not appear in search results by default.
- Reserved rooms are clearly labelled "Reserved".
- When a provider changes the status, the new status appears in search results and on the details page.

### M5 – Know when a listing was last updated
As Jharna, I want to know when a listing was last updated, so that I can judge whether its information is likely to be accurate.

**Acceptance criteria:**
- Every listing shows "Last updated: [date]".
- The date changes whenever the provider edits the listing or changes its status.
- A listing not updated for more than 14 days shows the label "May be out of date".

### M6 – Request a viewing
As Jharna, I want to ask the provider for a viewing, so that I can see the room in person before deciding to rent it.

**Acceptance criteria:**
- A "Request viewing" button appears on rooms that are Available or Reserved.
- The request includes the seeker's name, a contact method and a preferred date and time.
- After sending, the seeker sees "Viewing request sent".
- The provider sees the request linked to the correct room.

### M7 – See rooms I have already opened, without internet
As Jharna, I want to see the details of rooms I have already opened when I have no internet connection, so that I can still check them on a poor or missing connection.

**Acceptance criteria:**
- Room details that were opened while online can be opened again offline.
- Offline pages show "Offline – last checked [date and time]".
- The app shows "Connect to the internet to check current availability" instead of showing an old status as current.
- Search and viewing requests show a clear message that they need an internet connection.

### M8 – Manage my room listings (room provider)
As a room provider, I want to add, edit and remove my room listings and update their status, so that seekers see accurate information about my rooms.

**Acceptance criteria:**
- A provider can add a listing with: title, location/postcode, monthly rent, bills included (yes/no), room type, available date, at least one photo and a description.
- A provider can edit or delete their own listings, and change the status (Available / Reserved / Booked).
- Changes appear in search results straight away.
- A provider cannot edit or delete another provider's listing.

---

## Should have (3 stories)

### S1 – Save favourite rooms
As Jharna, I want to save rooms I am interested in, so that I can compare them later without searching again.

**Acceptance criteria:**
- The user can save a room and remove it from favourites.
- A "Saved rooms" page lists saved rooms with photo, rent, location and status.

### S2 – Report a misleading listing
As Jharna, I want to report a listing that is wrong or misleading, so that other students are protected.

**Acceptance criteria:**
- A "Report listing" option on the details page lets the user choose a reason (e.g. "Already booked", "Wrong price", "Suspicious").
- After sending, the user sees "Report sent".
- An admin can see a list of reports for each listing.

### S3 – See licence information given by the provider
As Jharna, I want to see whether the provider has given an HMO licence number, so that I can check whether the property may be legally let.

**Acceptance criteria:**
- A provider can enter an HMO licence number (optional).
- If given, the details page shows the number with the label "Provided by the landlord – not verified by RoomPaau".
- If not given, the page shows "No licence information provided".

---

## Could have (2 stories)

### C1 – Share a listing with friends
As Jharna, I want to share a room with friends and classmates, so that I can ask for their opinion or help.

**Acceptance criteria:**
- A "Share" button opens the phone's share options with a link or text about the room.

### C2 – More filters
As Jharna, I want to filter by bills included and move-in date, so that I find rooms that fit my situation faster.

**Acceptance criteria:**
- The user can filter by "Bills included" and "Available from [date]".
- Results update to show only matching rooms.

---

## Won't have (this version)

- Real in-app payments and deposit handling
- Real identity or licence verification
- Map view, rent reminders and alerts for new rooms (moved from the Project Summary; may be added later if time allows)
- AI helper as a core feature (kept instead as a possible mini project; see below)
- Whole flats and houses, and buying or selling property
- Adverts from other companies

---

## Link to the assessment brief

The brief asks for a mobile app with interactive user interfaces, data management, API integration, server-side functionality and offline capabilities, plus a self-directed mini project. Each Must story covers at least one of these:

| Story | Interactive UI | Data management | API integration | Server-side | Offline |
|---|---|---|---|---|---|
| M1 Account and role | ✓ | ✓ | ✓ | ✓ (log-in, roles) | |
| M2 Find by location and budget | ✓ | ✓ | ✓ | ✓ (search query) | |
| M3 Full details and costs | ✓ | ✓ | ✓ | ✓ (deposit calculated on the server) | |
| M4 Availability status | ✓ | ✓ | ✓ | ✓ | |
| M5 Last updated | ✓ | ✓ | ✓ | ✓ | |
| M6 Request a viewing | ✓ | ✓ | ✓ | ✓ (saves request) | |
| M7 Rooms already opened, offline | ✓ | ✓ (local cache) | | | ✓ |
| M8 Manage listings | ✓ | ✓ | ✓ | ✓ (only owner can edit) | |

### Mini project candidates (to decide later)

The brief says the mini project must go beyond the workshop materials. These ideas come from my research and could become the mini project:

- **AI or FAQ helper** for first-time renters in the UK (from the Project Summary, C1).
- **Automatic freshness check:** listings not confirmed by the provider for a set number of days are hidden (extends M4 and M5).
- **Camera and location:** take room photos in the app, and show rooms near the user's location.

---

## Priority check (Week 2 slides)

- **8 Must** stories, within the 5–8 rule of thumb for a 12-week solo build.
- 8 Must / 3 Should / 2 Could = about **62% / 23% / 15%**, close to the 60 / 20 / 20 guide.
- Test used for each Must: *"If this is cut, does the app still solve Jharna's core problem (finding a room that is really available, with clear costs)?"*
