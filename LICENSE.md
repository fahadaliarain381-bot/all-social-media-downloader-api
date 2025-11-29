import fetch from "node-fetch";

export default async function handler(req, res) {
  const { url, search } = req.query;

  if (!url && !search) {
    res.status(400).json({ status: false, message: "Please provide url or search parameter" });
    return;
  }

  try {
    let apiResponse = {};
    let platform = "";

    if (url) {
      const lowerUrl = url.toLowerCase();

      if (lowerUrl.includes("youtube.com") || lowerUrl.includes("youtu.be")) {
        platform = "youtube";
        apiResponse = await fetch(`https://yt-api.apis-bj-devs.workers.dev/?url=${encodeURIComponent(url)}`)
          .then(r => r.json());

      } else if (lowerUrl.includes("facebook.com")) {
        platform = "facebook";
        apiResponse = await fetch(`https://fb-api.apis-bj-devs.workers.dev/?url=${encodeURIComponent(url)}`)
          .then(r => r.json());

      } else if (lowerUrl.includes("instagram.com")) {
        platform = "instagram";
        apiResponse = await fetch(`https://ig-api.apis-bj-devs.workers.dev/?url=${encodeURIComponent(url)}`)
          .then(r => r.json());

      } else if (lowerUrl.includes("tiktok.com")) {
        platform = "tiktok";
        apiResponse = await fetch(`https://tiktok-api.apis-bj-devs.workers.dev/?url=${encodeURIComponent(url)}`)
          .then(r => r.json());

      } else if (lowerUrl.includes("x.com") || lowerUrl.includes("twitter.com")) {
        platform = "twitter";
        apiResponse = await fetch(`https://x-api.apis-bj-devs.workers.dev/?url=${encodeURIComponent(url)}`)
          .then(r => r.json());

      } else {
        platform = "unknown";
        apiResponse = { status: false, message: "Platform not supported" };
      }

    } else if (search) {
      // Pinterest search
      platform = "pinterest";
      apiResponse = await fetch(`https://pinterest-search.apis-bj-devs.workers.dev/?search=${encodeURIComponent(search)}`)
        .then(r => r.json());
    }

    res.status(200).json({ status: true, platform, result: apiResponse });

  } catch (err) {
    res.status(500).json({ status: false, message: "Error fetching data", error: err.toString() });
  }
}
