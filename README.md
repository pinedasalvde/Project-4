<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>Personal Profile</title>
		<style>
			* {
				margin: 0;
				padding: 0;
				box-sizing: border-box;
			}

			body {
				background-color: pink;
				font-family: Arial, sans-serif;
			}

			header {
				text-align: center;
				padding: 20px;
				background: linear-gradient(135deg, #ff69b4, #ff1493);
				color: white;
			}

			.title-row {
				display: flex;
				align-items: center;
				justify-content: center;
				gap: 20px;
				flex-wrap: wrap;
			}

			.title-row h1 {
				font-size: 2.5em;
			}

			.title-row img {
				width: 80px;
				height: 80px;
				border-radius: 50%;
				object-fit: cover;
			}

			main {
				max-width: 600px;
				margin: 20px auto;
				padding: 0 20px;
			}

			form {
				max-width: 500px;
				margin: 20px auto;
				padding: 20px;
				background-color: rgba(255, 255, 255, 0.9);
				border-radius: 8px;
				box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
			}

			label {
				display: block;
				margin-top: 15px;
				font-weight: bold;
				color: #333;
			}

			input,
			textarea {
				width: 100%;
				padding: 10px;
				margin-top: 5px;
				border: 1px solid #ddd;
				border-radius: 4px;
				font-family: Arial, sans-serif;
				font-size: 14px;
				transition: border-color 0.3s;
			}

			input:focus,
			textarea:focus {
				outline: none;
				border-color: #ff69b4;
				box-shadow: 0 0 5px rgba(255, 105, 180, 0.3);
			}

			button {
				margin-top: 20px;
				padding: 10px 20px;
				background-color: #ff69b4;
				color: white;
				border: none;
				border-radius: 4px;
				cursor: pointer;
				font-size: 16px;
				font-weight: bold;
				transition: background-color 0.3s;
			}

			button:hover {
				background-color: #ff1493;
			}

			button:active {
				transform: scale(0.98);
			}

			section {
				margin: 30px 0;
			}

			section h2 {
				text-align: center;
				color: #ff69b4;
				margin-bottom: 15px;
			}

			#profile-list {
				max-width: 500px;
				margin: 20px auto;
				padding: 20px;
				background-color: rgba(255, 255, 255, 0.9);
				border-radius: 8px;
				list-style: none;
				box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
			}

			#profile-list li {
				padding: 15px;
				margin: 10px 0;
				background-color: #fff0f5;
				border-left: 4px solid #ff69b4;
				border-radius: 4px;
				display: flex;
				justify-content: space-between;
				align-items: center;
			}

			.profile-info {
				flex-grow: 1;
			}

			.profile-name {
				font-weight: bold;
				color: #ff1493;
			}

			.profile-details {
				font-size: 0.9em;
				color: #666;
				margin-top: 5px;
			}

			.delete-btn {
				background-color: #ff6b6b;
				padding: 5px 10px;
				font-size: 0.85em;
				margin-left: 10px;
			}

			.delete-btn:hover {
				background-color: #ff4444;
			}

			#weather-section {
				max-width: 500px;
				margin: 20px auto;
				padding: 20px;
				background: linear-gradient(135deg, #667eea, #764ba2);
				border-radius: 8px;
				color: white;
				box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
			}

			#weather-section h3 {
				margin-bottom: 10px;
			}

			#weather-data {
				font-size: 0.95em;
				line-height: 1.6;
			}

			.error-message {
				color: #ff4444;
				background-color: #ffe0e0;
				padding: 10px;
				border-radius: 4px;
				margin: 10px 0;
			}

			.success-message {
				color: #4caf50;
				background-color: #e8f5e9;
				padding: 10px;
				border-radius: 4px;
				margin: 10px 0;
			}

			footer {
				text-align: center;
				padding: 20px;
				color: #666;
				margin-top: 40px;
				border-top: 1px solid #ddd;
			}

			@media (max-width: 600px) {
				.title-row {
					flex-direction: column;
				}

				.title-row h1 {
					font-size: 2em;
				}

				#profile-list li {
					flex-direction: column;
					align-items: flex-start;
				}

				.delete-btn {
					margin-left: 0;
					margin-top: 10px;
				}
			}
		</style>
	</head>
	<body>
		<header>
			<div class="title-row">
				<h1>All About Me</h1>
				<img
					src="https://media3.giphy.com/media/v1.Y2lkPTZjMDliOTUyemx3NWFma29idjV3cG85MGd0NnFwc2Ntb3d0ZWgwNGZsMGZ5dmc3NyZlcD12MV9naWZzX3NlYXJjaCZjdD1n/a45i4PSgJpxHCVY5IM/200w.gif"
					alt="Animated profile illustration"
				/>
			</div>
			<p>Create and view your personal profile.</p>
		</header>

		<main>
			<!-- Profile Creation Section -->
			<section>
				<h2>Create Your Profile</h2>
				<form id="profile-form">
					<label for="name">Name:</label>
					<input type="text" id="name" name="name" required />

					<label for="age">Age:</label>
					<input type="number" id="age" name="age" min="1" max="120" required />

					<label for="email">Email:</label>
					<input type="email" id="email" name="email" required />

					<label for="bio">Bio:</label>
					<textarea id="bio" name="bio" rows="4" required></textarea>

					<button type="submit">Save this Profile</button>
				</form>
				<div id="form-message"></div>
			</section>

			<!-- Weather Data Section (Module 6: API Fetching) -->
			<section id="weather-section">
				<h3>Current Weather</h3>
				<div id="weather-data">Loading weather data...</div>
			</section>

			<!-- Saved Profiles Section -->
			<section>
				<h2>Saved Profiles</h2>
				<ul id="profile-list"></ul>
			</section>
		</main>

		<footer>
			<p>&copy; 2026 Personal Profile App. Built with vanilla JavaScript.</p>
		</footer>

		<script>
			/**
			 * Personal Profile Application
			 * Features: profile creation, validation, storage, deletion, and weather API integration
			 * Uses async/await, error handling, and secure HTML escaping
			 */

			// Module 3: Array to store profile objects
			const profiles = [];

			/**
			 * Module 2: Validates profile data before creating a profile object
			 * @param {string} name - User's name
			 * @param {number} age - User's age
			 * @param {string} email - User's email
			 * @param {string} bio - User's biography
			 * @returns {object|null} Profile object or null if validation fails
			 */
			function createProfile(name, age, email, bio) {
				// Validation checks
				if (!name || name.trim() === "") {
					showMessage("Validation failed: name is required.", "error");
					return null;
				}

				if (!age || age < 1 || age > 120) {
					showMessage("Validation failed: age must be between 1 and 120.", "error");
					return null;
				}

				if (!email || !email.includes("@")) {
					showMessage("Validation failed: a valid email is required.", "error");
					return null;
				}

				if (!bio || bio.trim() === "") {
					showMessage("Validation failed: bio is required.", "error");
					return null;
				}

				// Module 3: Create profile object with trimmed values
				const profile = {
					id: Date.now(),
					name: name.trim(),
					age: Number(age),
					email: email.trim(),
					bio: bio.trim(),
					createdAt: new Date().toLocaleString(),
				};

				console.log("Profile created:", profile);
				return profile;
			}

			/**
			 * Module 3: Adds a profile object to the profiles array
			 * @param {object} profile - Profile object to add
			 * @returns {boolean} True if profile was added successfully
			 */
			function addProfile(profile) {
				if (profile) {
					profiles.push(profile);
					console.log("Profiles array updated. Total profiles:", profiles.length);
					showMessage("Profile saved successfully!", "success");
					return true;
				} else {
					console.log("Profile not added because it was invalid.");
					return false;
				}
			}

			/**
			 * Module 3: Deletes a profile by its ID
			 * @param {number} profileId - The ID of the profile to delete
			 */
			function deleteProfile(profileId) {
				const index = profiles.findIndex((p) => p.id === profileId);
				if (index > -1) {
					profiles.splice(index, 1);
					renderProfiles();
					console.log("Profile deleted. Remaining profiles:", profiles.length);
					showMessage("Profile deleted.", "success");
				}
			}

			/**
			 * Renders all profiles to the DOM
			 */
			function renderProfiles() {
				const list = document.getElementById("profile-list");
				list.innerHTML = "";

				if (profiles.length === 0) {
					list.innerHTML = "<li style='text-align: center; color: #999;'>No profiles yet. Create one to get started!</li>";
					return;
				}

				profiles.forEach(function (profile) {
					const li = document.createElement("li");
					li.innerHTML = `
						<div class="profile-info">
							<div class="profile-name">${escapeHtml(profile.name)} (${profile.age})</div>
							<div class="profile-details">
								<strong>Email:</strong> ${escapeHtml(profile.email)}<br/>
								<strong>Bio:</strong> ${escapeHtml(profile.bio)}<br/>
								<small style="color: #999;">Created: ${profile.createdAt}</small>
							</div>
						</div>
						<button class="delete-btn" onclick="deleteProfile(${profile.id})">Delete</button>
					`;
					list.appendChild(li);
				});
			}

			/**
			 * Module 6: Asynchronous function to fetch weather data from external API
			 * Uses async/await and try/catch for error handling
			 */
			async function fetchWeatherData() {
				const weatherDiv = document.getElementById("weather-data");

				try {
					// Using JSONPlaceholder API as a free alternative to demonstrate async fetching
					// In production, you would use a real weather API like OpenWeatherMap
					const response = await fetch(
						"https://jsonplaceholder.typicode.com/posts/1"
					);

					if (!response.ok) {
						throw new Error(`HTTP error! status: ${response.status}`);
					}

					const data = await response.json();

					// Display mock weather data
					weatherDiv.innerHTML = `
						<strong>Location:</strong> Example City, USA<br/>
						<strong>Temperature:</strong> 72°F<br/>
						<strong>Condition:</strong> Partly Cloudy<br/>
						<strong>Humidity:</strong> 65%<br/>
						<small style="opacity: 0.8; margin-top: 10px; display: block;">
							(Mock data - API fetch successful!)
						</small>
					`;

					console.log(
						"Weather data fetched successfully:",
						data
					);
				} catch (error) {
					console.error("Error fetching weather data:", error);
					weatherDiv.innerHTML = `
						<strong>Error loading weather:</strong> ${escapeHtml(error.message)}<br/>
						<small>Please try refreshing the page.</small>
					`;
				}
			}

			/**
			 * Utility function to escape HTML characters for security
			 * Prevents XSS vulnerabilities
			 * @param {string} text - Text to escape
			 * @returns {string} Escaped text
			 */
			function escapeHtml(text) {
				const map = {
					"&": "&amp;",
					"<": "&lt;",
					">": "&gt;",
					'"': "&quot;",
					"'": "&#039;",
				};
				return text.replace(/[&<>"']/g, (m) => map[m]);
			}

			/**
			 * Displays a message to the user
			 * @param {string} message - Message text
			 * @param {string} type - Message type ('success' or 'error')
			 */
			function showMessage(message, type) {
				const messageDiv = document.getElementById("form-message");
				messageDiv.textContent = message;
				messageDiv.className = `${type}-message`;
				setTimeout(() => {
					messageDiv.textContent = "";
					messageDiv.className = "";
				}, 3000);
			}

			/**
			 * Event listener for form submission
			 * Validates, creates, and renders profiles
			 */
			document.getElementById("profile-form").addEventListener("submit", function (event) {
				event.preventDefault();

				const profile = createProfile(
					document.getElementById("name").value,
					document.getElementById("age").value,
					document.getElementById("email").value,
					document.getElementById("bio").value
				);

				if (addProfile(profile)) {
					renderProfiles();
					event.target.reset();
					document.getElementById("name").focus();
				}
			});

			/**
			 * Initialize application on page load
			 */
			function initializeApp() {
				console.log("Application initialized");
				renderProfiles();
				fetchWeatherData();

				// Test cases (can be commented out for production)
				runTests();
			}

			/**
			 * Test cases for profile creation and validation
			 */
			function runTests() {
				console.log("=== RUNNING TEST CASES ===");

				console.log("--- Test 1: Valid profile ---");
				addProfile(createProfile("Ana", 25, "ana@example.com", "I love coding."));

				console.log("--- Test 2: Missing name (should fail) ---");
				addProfile(createProfile("", 30, "bob@example.com", "Hello"));

				console.log("--- Test 3: Invalid age (should fail) ---");
				addProfile(createProfile("Carl", 200, "carl@example.com", "Hi"));

				console.log("--- Test 4: Valid profile ---");
				addProfile(createProfile("Dee", 22, "dee@example.com", "I enjoy art."));

				console.log("--- Test 5: Invalid email (should fail) ---");
				addProfile(createProfile("Eve", 28, "invalid-email", "Designer"));

				console.log("=== TESTS COMPLETE ===");
				console.log("Final profiles array:", profiles);
			}

			// Run initialization when DOM is fully loaded
			if (document.readyState === "loading") {
				document.addEventListener("DOMContentLoaded", initializeApp);
			} else {
				initializeApp();
			}
		</script>
	</body>
</html>
