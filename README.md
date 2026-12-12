# Cineville Douban Helper

A Chrome extension that adds film ratings, metadata and quick links to Cineville showtime listings.

## Before you book a ticket

Suppose you're browsing this weekend's screenings on Cineville Germany and see a film listed under an unfamiliar German title. Look beside the film title for its Douban rating, alternate titles, year and director, when available. Click **豆瓣 (Douban)** to check the rating and read reviews, **LB (Letterboxd)** for viewer reviews and a synopsis, or **IMDb** for more details such as cast and runtime. The links open in a new tab, so your showtime listing stays open while you decide what to book.

The extension links to the film's IMDb or Douban page when it finds the corresponding ID, and uses the IMDb title ID to look up the film on Letterboxd. If it can't find the relevant ID, it gives you a search link. For films with similar titles, check the year and director to confirm the match. The rating shown on the listing comes from Douban.

## Supported sites

- Cineville Germany (`cineville.de`)
- Cineville Netherlands (`cineville.nl`)
- Cineville Belgium (`cinevillepass.be`)
- Cineville Sweden (`cinevillebio.se`)
- Selected film listings on `18tickets.it` are also configured in the GitHub version.

On Cineville, look for the buttons on pages such as **Showtimes**, **Now playing** and **Coming soon**. The extension adds controls as film listings update when you switch dates, cities or languages.

## Install

1. Install [Cineville Douban Helper from the Chrome Web Store](https://chromewebstore.google.com/detail/cineville-douban-helper/ifaahdeeaffoopdpgologaflgehhmlfo).
2. Open or reload a supported listings page. The buttons appear next to film titles the extension recognizes.

To try the GitHub version, download and unzip the repository or clone it:

```sh
git clone https://github.com/XuanouYe/Cineville-Douban.git
```

Open `chrome://extensions`, enable **Developer mode**, select **Load unpacked**, and choose the folder containing `manifest.json`.

## Data and privacy

The extension works in Chrome without an account. It sends film-title or film-ID queries to IMDb and Douban and caches matching film metadata in local Chrome storage. Letterboxd opens when you click **LB**.

If a rating or film detail is missing, use the search buttons to look it up manually. For a wrong match or missing buttons, [open an issue](https://github.com/XuanouYe/Cineville-Douban/issues) with the listing URL, the film title and the expected match.
