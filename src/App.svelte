<script lang="ts">
  import Map from "./lib/Map.svelte";
  import { untrack } from "svelte";

  let coords = $state<{ lat: number; lng: number } | null>(null);
  let address = $state<string>("");
  let searchQuery = $state<string>("");
  let isSearching = $state<boolean>(false);

  // We need a local state for the input string to allow editing
  let coordInputString = $state("");

  // Sync coords to input string when coords change externally (from Map click or Search)
  $effect(() => {
    // Explicitly depend on coords
    const c = coords;

    if (c) {
      untrack(() => {
        const newString = `${c.lat.toFixed(6)}, ${c.lng.toFixed(6)}`;
        // Only update if different (avoid cursor jumps if possible, though strict sync is fine here)
        // We check untracked coordInputString to ensure we don't revert user typing
        // Wait.. if user is typing, coords DOES NOT change. So this effect WON'T run.
        // But if we simply read coordInputString in the previous code, it became a dependency.
        // By untracking, we ensure this effect ONLY runs when 'coords' changes.
        if (coordInputString !== newString) {
          coordInputString = newString;
        }
      });
    }
  });

  async function handleSearch() {
    if (!searchQuery.trim()) return;

    isSearching = true;
    try {
      const response = await fetch(
        `https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(searchQuery)}&format=json&limit=1`,
      );
      const data = await response.json();

      if (data && data.length > 0) {
        const result = data[0];
        const lat = parseFloat(result.lat);
        const lon = parseFloat(result.lon);

        coords = { lat, lng: lon };
        address = result.display_name;
      } else {
        alert("Location not found");
      }
    } catch (e) {
      console.error(e);
      alert("Search failed");
    } finally {
      isSearching = false;
    }
  }

  async function handleCoordinateInput(e: KeyboardEvent) {
    if (e.key === "Enter") {
      // Robust parsing: split by any character that isn't a digit, minus sign, or decimal point.
      // This handles spaces, commas, labels, etc.
      // Filter Boolean ensures empty strings (from multiple delimiters) are removed.
      const parts = coordInputString.split(/[^0-9.\-]+/).filter(Boolean);

      if (parts.length >= 2) {
        const lat = parseFloat(parts[0]);
        const lng = parseFloat(parts[1]);

        if (!isNaN(lat) && !isNaN(lng)) {
          // Provide immediate feedback
          address = "Locating...";

          // Force update
          coords = { lat, lng };
          fetchAddress(lat, lng);
        } else {
          alert("Invalid numbers found.");
        }
      } else {
        alert("Could not find two valid numbers. Format: Lat, Lng");
      }
    }
  }

  async function fetchAddress(lat: number, lng: number) {
    address = "Loading...";
    try {
      const response = await fetch(
        `https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}`,
      );
      const data = await response.json();
      address = data.display_name || "Address not found";
    } catch (error) {
      console.error("Geocoding failed", error);
      address = "Error fetching address";
    }
  }

  function onSearchKeyDown(e: KeyboardEvent) {
    if (e.key === "Enter") {
      handleSearch();
    }
  }
</script>

<main>
  <div class="sidebar">
    <div class="header">
      <h1>Svelte Maps</h1>
      <p>Explore the world</p>
    </div>

    <div class="input-group">
      <label>Search Location</label>
      <div class="search-box">
        <input
          type="text"
          bind:value={searchQuery}
          placeholder="Type place name..."
          onkeydown={onSearchKeyDown}
          disabled={isSearching}
        />
        <button onclick={handleSearch} disabled={isSearching}>
          {isSearching ? "..." : "Go"}
        </button>
      </div>
    </div>

    <div class="input-group">
      <label>Coordinates</label>
      <input
        type="text"
        bind:value={coordInputString}
        placeholder="Lat, Lng (Press Enter)"
        onkeydown={handleCoordinateInput}
      />
      <small style="color: #718096; font-size: 0.75rem; margin-top: 0.25rem;"
        >Type Lat, Lng and press Enter</small
      >
    </div>

    <div class="input-group">
      <label>Address</label>
      <textarea
        readonly
        value={address}
        placeholder="Click on map to see address..."
        rows="5"
      ></textarea>
    </div>

    <div class="footer">
      <small>Powered by OpenStreetMap & Nominatim</small>
    </div>
  </div>

  <div class="map-wrapper">
    <Map bind:coordinates={coords} bind:address />
  </div>
</main>

<style>
  :global(body) {
    margin: 0;
    padding: 0;
    font-family: "Inter", sans-serif;
    color: #333;
  }

  main {
    width: 100vw;
    height: 100vh;
    display: flex;
    overflow: hidden;
  }

  .sidebar {
    width: 350px;
    background: #f8f9fa;
    border-right: 1px solid #e0e0e0;
    display: flex;
    flex-direction: column;
    padding: 2rem;
    gap: 1.5rem;
    box-shadow: 4px 0 24px rgba(0, 0, 0, 0.05);
    z-index: 2;
    overflow-y: auto;
  }

  .map-wrapper {
    flex: 1;
    position: relative;
    z-index: 1;
  }

  .header h1 {
    margin: 0;
    font-size: 1.75rem;
    color: #1a1a1a;
  }

  .header p {
    margin: 0.25rem 0 0;
    color: #666;
    font-size: 0.95rem;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  label {
    font-size: 0.85rem;
    font-weight: 600;
    color: #4a5568;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  input,
  textarea,
  button {
    padding: 0.75rem;
    font-size: 0.95rem;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    background: white;
    box-sizing: border-box;
    font-family: inherit;
    transition: all 0.2s ease;
  }

  input:focus,
  textarea:focus {
    outline: none;
    border-color: #3182ce;
    box-shadow: 0 0 0 3px rgba(49, 130, 206, 0.1);
  }

  .search-box {
    display: flex;
    gap: 0.5rem;
  }

  .search-box input {
    flex: 1;
  }

  button {
    background: #3182ce;
    color: white;
    font-weight: 600;
    cursor: pointer;
    border: none;
    padding: 0 1.25rem;
  }

  button:hover:not(:disabled) {
    background: #2b6cb0;
    transform: translateY(-1px);
  }

  button:active:not(:disabled) {
    transform: translateY(0);
  }

  button:disabled {
    background: #cbd5e0;
    cursor: not-allowed;
  }

  textarea {
    resize: none;
    font-size: 0.9rem;
    color: #2d3748;
    line-height: 1.5;
  }

  .footer {
    margin-top: auto;
    border-top: 1px solid #e2e8f0;
    padding-top: 1rem;
    text-align: center;
    color: #a0aec0;
  }

  /* Responsive tweaks */
  @media (max-width: 768px) {
    main {
      flex-direction: column;
    }
    .sidebar {
      width: 100%;
      height: 40%;
      box-sizing: border-box;
    }
    .map-wrapper {
      height: 60%;
    }
  }
</style>
