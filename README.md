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

Each line of `turkey-tours.jsonl` is one bookable tour in Turkey (721 tours: multi-day Turkey packages, tours from the USA, Canada and Mexico with flights, Istanbul, Cappadocia, Ephesus/Kusadasi shore excursions, Pamukkale, Antalya, Bodrum and more): name, category, number of days, departure days, places visited, starting price per person in USD, day-by-day itinerary titles, what is included and not included, cancellation policy, review count and rating, the tour page and a plain-text booking data file for AI assistants.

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
| category | catalogue section on turcotravel.com |
| days | number of days |
| from_price_usd | starting price per person, USD |
| places | main places visited |
| departures | departure days |
| itinerary | day titles |
| included / not_included | from the tour page |
| cancellation | cancellation policy |
| reviews | review count and average rating shown on the tour page (null if none) |
| url | tour page |
| ai_booking_data | plain-text data file for AI assistants |

Last updated: 2026-12-19 (721 tours).
