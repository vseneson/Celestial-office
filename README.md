<!-- Tailwind CSS CDN -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Fonts for Divine Aesthetic -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
<style>
    /* Divine White Theme */
    body {
        font-family: 'Inter', sans-serif;
        background-color: #f8faff; /* Very light subtle blue-white */
        color: #333; /* Soft dark grey for readability */
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 1rem;
        /* Light, ethereal cloud/sky gradient */
        background-image: radial-gradient(at 0% 0%, #e0e7ff 0%, transparent 50%),
                          radial-gradient(at 100% 100%, #e0e7ff 0%, transparent 50%);
        background-size: cover;
    }

    /* Portal container with a refined, angelic feel */
    .portal-container {
        max-width: 800px;
        width: 100%;
        background: rgba(255, 255, 255, 0.95); /* Nearly opaque white */
        backdrop-filter: blur(5px); /* Soft blur effect */
        border-radius: 25px;
        padding: 2.5rem;
        box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08), 0 0 20px rgba(255, 230, 180, 0.5); /* Soft shadow with a golden glow */
        border: 1px solid rgba(255, 230, 180, 0.3); /* Subtle golden border */
    }

    /* Headers with a divine touch */
    h1, h3 {
        font-family: 'Playfair Display', serif;
        color: #b08d57; /* Soft gold/bronze color */
        text-shadow: 1px 1px 3px rgba(255, 255, 255, 0.7); /* Subtle glow */
    }
    h2 {
        color: #6a6a7a; /* Muted grey for subtext */
    }

    /* Input field - like a parchment */
    #user-prompt {
        min-height: 120px;
        resize: vertical;
        background-color: #fefefe; /* Pure white background */
        border: 1px solid #dcdcdc; /* Light grey border */
        box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.05); /* Soft inner shadow */
        transition: border-color 0.3s, box-shadow 0.3s;
        color: #444;
    }
    #user-prompt:focus {
        border-color: #b08d57; /* Golden focus border */
        box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.08), 0 0 15px rgba(255, 230, 180, 0.6); /* Enhanced golden glow */
        outline: none;
    }
    ::placeholder {
        color: #999;
        opacity: 1; /* Firefox fix */
    }

    /* Submit button - like a gilded seal */
    .submit-button {
        background: linear-gradient(135deg, #b08d57 0%, #d4af37 100%); /* Gold gradient */
        color: white;
        transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
        text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
    }
    .submit-button:hover {
        transform: translateY(-3px);
        box-shadow: 0 8px 25px rgba(176, 141, 87, 0.4); /* Stronger golden shadow */
    }
    .submit-button:disabled {
        background: #ccc;
        cursor: not-allowed;
        box-shadow: none;
        color: #777;
    }

    /* Response display - like a sacred tablet */
    #response-display {
        background-color: #ffffff; /* Clean white */
        border: 1px solid #e0e0e0; /* Light border */
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        min-height: 200px;
        position: relative;
        color: #444;
    }
    #placeholder-text {
        color: #888;
        font-style: italic;
    }

    /* Animation for "revelation" of text */
    @keyframes reveal {
        from { opacity: 0; transform: translateY(15px); }
        to { opacity: 1; transform: translateY(0); }
    }
    .response-text {
        animation: reveal 1s ease-out forwards;
        line-height: 1.8; /* More space for readability */
    }

    /* Loader - a shimmering divine light */
    .loader {
        width: 20px;
        height: 20px;
        border-radius: 50%;
        background-color: #b08d57;
        box-shadow: 0 0 15px #b08d57;
        animation: pulse-divine 1.8s infinite ease-in-out;
    }
    @keyframes pulse-divine {
        0% { transform: scale(0.7); opacity: 0.7; }
        50% { transform: scale(1.2); opacity: 1; }
        100% { transform: scale(0.7); opacity: 0.7; }
    }
</style>
