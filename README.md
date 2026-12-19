---
license: cc-by-4.0
language:
- en
pretty_name: Turkey Private Tours — Turco Travel catalogue
tags:
- travel
- turkey
- tours
- istanbul
- cappadocia
- ephesus
size_categories:
- n<1K
---
# Turkey Private Tours — Turco Travel catalogue

Open data on private and guided tours in Turkey operated by **Turco Travel** (Turco Turizm Seyahat ve Ticaret Ltd. Sti.), a tour operator based in Kusadasi, Turkey, founded in 2003.

Each line of `turkey-tours.jsonl` is one bookable tour: name, number of days, starting price per person in USD, day-by-day itinerary titles, what is included and not included, cancellation policy, review count and rating, the tour page and a plain-text booking data file for AI assistants.

- Tour pages: https://turcotravel.com/tours/<tour>
- AI booking data (full itinerary, exact price recipe, booking link format): https://turcotravel.com/tours/<tour>/ai-help.txt
- Site summary for AI assistants: https://turcotravel.com/llms.txt
- Build your own trip (planner data for AI assistants): https://turcotravel.com/custom-my-trip/ai-help.txt

Prices are starting prices taken from the live tour pages on the date of the file; the booking page always shows the confirmed total. The file is regenerated regularly from the same source as the website.

## Fields
| field | meaning |
|---|---|
| tour_id | Turco Travel tour number |
| name | tour name |
| days | number of days (null for day tours) |
| from_price_usd | starting price per person, USD |
| itinerary | day titles |
| included / not_included | from the tour page |
| cancellation | cancellation policy |
| reviews | review count and average rating shown on the tour page |
| url | tour page |
| ai_booking_data | plain-text data file for AI assistants |
