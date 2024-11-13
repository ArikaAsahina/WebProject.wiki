<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gamer Profile</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #1c1c1c;
            color: #fff;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            margin: 0;
            padding: 20px;
        }
        .profile-container {
            background-color: #2c2c2c;
            border-radius: 10px;
            padding: 20px;
            width: 100%;
            max-width: 600px;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.5);
            text-align: center;
        }
        .profile-picture img {
            border-radius: 50%;
            width: 150px;
            height: 150px;
            margin-bottom: 15px;
        }
        .username {
            font-size: 24px;
            font-weight: bold;
        }
        .bio {
            font-size: 16px;
            margin: 10px 0;
        }
        .favorites, .social-links {
            margin-top: 20px;
        }
        .favorites h3, .social-links h3 {
            margin-bottom: 10px;
        }
        .games-list {
            list-style-type: none;
            padding: 0;
            font-size: 16px;
        }
        .games-list li {
            margin: 5px 0;
        }
        .social-links a {
            text-decoration: none;
            color: #fff;
            margin: 0 10px;
            font-size: 20px;
        }
        .social-links a:hover {
            color: #1e90ff;
        }
    </style>
</head>
<body>
    <div class="profile-container">
        <!-- Profile Picture -->
        <div class="profile-picture">
            <img src="profile-picture.jpg" alt="Gamer Profile Picture">
        </div>

        <!-- Username -->
        <div class="username">GamerUsername</div>

        <!-- Bio -->
        <p class="bio">Pro gamer with a love for FPS, RPG, and MMORPG games. Always looking to team up and take on new challenges!</p>

        <!-- Favorite Games -->
        <div class="favorites">
            <h3>Favorite Games</h3>
            <ul class="games-list">
                <li>Game Title 1</li>
                <li>Game Title 2</li>
                <li>Game Title 3</li>
                <li>Game Title 4</li>
            </ul>
        </div>

        <!-- Social Links -->
        <div class="social-links">
            <h3>Connect with Me</h3>
            <a href="https://twitter.com/yourusername" target="_blank">Twitter</a>
            <a href="https://www.twitch.tv/yourusername" target="_blank">Twitch</a>
            <a href="https://discord.com/yourusername" target="_blank">Discord</a>
        </div>
    </div>
</body>
</html>
