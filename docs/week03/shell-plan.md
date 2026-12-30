# Week 3 – RoomPaau Shell Plan


**Date:** 29 December 2026
**Workshop activity:** Plan the Shell (Week 3 lecture)
**Based on:** Room Seeker Journey in `docs/week02/navigation-map.png` and user stories M2, M3, M4, M5 and M6 in `docs/week02/user-stories.md`
**Language support:** My notes were written in Nepali and translated into English with Claude's help.

## Page plan

| Page name | Layout choice | Key controls | Navigates to |
|---|---|---|---|
| **Search Rooms** | VerticalStackLayout | Label (Page title), Entry (Location), Entry (Min Rent – Keyboard="Numeric"), Entry (Max Rent – Keyboard="Numeric"), Button (Search) | Search Results |
| **Search Results** | CollectionView | Image (Room photo), Label (Room type, Location, Rent, Availability status, Last updated) | Room Details |
| **Room Details** | ScrollView containing VerticalStackLayout | Image (Room photo), Label (Description, Monthly/Weekly rent, Deposit, Bills, Availability status, Last updated, Never pay before viewing), Button (Request Viewing) | Request Viewing |
| **Request Viewing** | Grid | Label, Entry (Name, Contact), DatePicker, TimePicker, Button (Send Request) | Show confirmation popup → Search Results |

## Notes

- **Numeric keyboard:** Using `Keyboard="Numeric"` for Min Rent and Max Rent makes it easier to type numbers on a mobile phone.
- **ScrollView:** Room Details holds a lot of information, so the VerticalStackLayout is placed inside a ScrollView. This lets the user scroll up and down on a small mobile screen.
- **DatePicker and TimePicker:** I included DatePicker and TimePicker beyond the lecture examples to make selecting a preferred viewing date and time easier for users.
- **Confirmation:** After tapping Send Request, a popup shows "Viewing request sent" instead of a separate fifth page. The app then returns to Search Results.

## Navigation and routing

- **Search Rooms:** As the initial page, it uses a `ShellContent` in `AppShell.xaml`.
- **Search Results, Room Details, Request Viewing:** These pages are reached by navigation, so they are registered with `Routing.RegisterRoute` in `AppShell.xaml.cs`.
