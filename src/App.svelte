<script lang="ts">
  import Map from "./lib/Map.svelte";
  import { untrack } from "svelte";

  let coords = $state<{ lat: number; lng: number } | null>(null);
  let address = $state<string>("");
  let searchQuery = $state<string>("");
  let isSearching = $state<boolean>(false);

  // Saved locations state
  type SavedLocation = {
    id: number;
    lat: number;
    lng: number;
    address: string;
    timestamp: string;
  };

  let savedLocations = $state<SavedLocation[]>([]);
  let showSaveSuccess = $state(false);

  // We need a local state for the input string to allow editing
  let coordInputString = $state("");

  // Sync coords to input string when coords change externally (from Map click or Search)
  $effect(() => {
    // Explicitly depend on coords
    const c = coords;

    if (c) {
      untrack(() => {
        const newString = `${c.lat.toFixed(6)}, ${c.lng.toFixed(6)}`;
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
      const parts = coordInputString.split(/[^0-9.\-]+/).filter(Boolean);

      if (parts.length >= 2) {
        const lat = parseFloat(parts[0]);
        const lng = parseFloat(parts[1]);

        if (!isNaN(lat) && !isNaN(lng)) {
          address = "Locating...";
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

  function saveLocation() {
    if (!coords) {
      alert("No location selected!");
      return;
    }

    const newLoc: SavedLocation = {
      id: Date.now(),
      lat: coords.lat,
      lng: coords.lng,
      address: address || "Unknown Address",
      timestamp: new Date().toLocaleTimeString(),
    };

    savedLocations = [newLoc, ...savedLocations];

    // Simple feedback
    showSaveSuccess = true;
    setTimeout(() => (showSaveSuccess = false), 2000);
  }

  function restoreLocation(loc: SavedLocation) {
    coords = { lat: loc.lat, lng: loc.lng };
    address = loc.address;
    // Map effect will handle the flyTo
  }

  function deleteLocation(e: Event, id: number) {
    e.stopPropagation(); // Prevent triggering restore
    savedLocations = savedLocations.filter((l) => l.id !== id);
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
    </div>

    <div class="input-group">
      <label>Address</label>
      <textarea
        readonly
        value={address}
        placeholder="Click on map to see address..."
        rows="4"
      ></textarea>
    </div>

    <button class="save-btn" onclick={saveLocation} disabled={!coords}>
      {showSaveSuccess ? "Saved!" : "Save Location"}
    </button>

    <div class="saved-list">
      <div class="list-header">
        <h2>Saved Locations</h2>
        <span class="badge">{savedLocations.length}</span>
      </div>

      {#if savedLocations.length === 0}
        <div class="empty-state">No saved locations yet.</div>
      {:else}
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Address</th>
                <th>Time</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody>
              {#each savedLocations as loc (loc.id)}
                <tr onclick={() => restoreLocation(loc)} class="clickable-row">
                  <td class="address-cell" title={loc.address}>{loc.address}</td
                  >
                  <td class="time-cell">{loc.timestamp}</td>
                  <td>
                    <button
                      class="delete-btn"
                      onclick={(e) => deleteLocation(e, loc.id)}>×</button
                    >
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>
      {/if}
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
    width: 380px; /* Widened slightly for table */
    background: #f8f9fa;
    border-right: 1px solid #e0e0e0;
    display: flex;
    flex-direction: column;
    padding: 1.5rem;
    gap: 1.25rem;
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
    font-size: 1.5rem;
    color: #1a1a1a;
  }

  .header p {
    margin: 0.25rem 0 0;
    color: #666;
    font-size: 0.9rem;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  label {
    font-size: 0.8rem;
    font-weight: 600;
    color: #4a5568;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  input,
  textarea,
  button {
    padding: 0.6rem;
    font-size: 0.9rem;
    border: 1px solid #e2e8f0;
    border-radius: 6px;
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
  }

  button:hover:not(:disabled) {
    filter: brightness(1.1);
    transform: translateY(-1px);
  }

  button:active:not(:disabled) {
    transform: translateY(0);
  }

  button:disabled {
    background: #cbd5e0;
    cursor: not-allowed;
    transform: none;
  }

  textarea {
    resize: none;
    font-size: 0.85rem;
    color: #2d3748;
    line-height: 1.5;
  }

  .save-btn {
    width: 100%;
    background: #38a169;
    padding: 0.75rem;
    font-size: 1rem;
    margin-bottom: 0.5rem;
  }

  .save-btn:hover:not(:disabled) {
    background: #2f855a;
  }

  .footer {
    margin-top: auto;
    border-top: 1px solid #e2e8f0;
    padding-top: 1rem;
    text-align: center;
    color: #a0aec0;
    font-size: 0.8rem;
  }

  /* Table Styles */
  .saved-list {
    background: white;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 0.5rem; /* inner padding */
    display: flex;
    flex-direction: column;
    flex: 1; /* Take remaining space */
    min-height: 200px;
    overflow: hidden;
  }

  .list-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.5rem;
    border-bottom: 1px solid #edf2f7;
    margin-bottom: 0.5rem;
  }

  .list-header h2 {
    margin: 0;
    font-size: 0.95rem;
    color: #2d3748;
  }

  .badge {
    background: #edf2f7;
    padding: 0.1rem 0.5rem;
    border-radius: 999px;
    font-size: 0.75rem;
    font-weight: bold;
    color: #4a5568;
  }

  .table-container {
    overflow-y: auto;
    flex: 1;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.85rem;
  }

  th {
    text-align: left;
    padding: 0.5rem;
    color: #718096;
    font-weight: 600;
    font-size: 0.75rem;
    border-bottom: 1px solid #e2e8f0;
    position: sticky;
    top: 0;
    background: white;
  }

  td {
    padding: 0.5rem;
    border-bottom: 1px solid #f7fafc;
    color: #4a5568;
  }

  .clickable-row {
    cursor: pointer;
    transition: background 0.15s;
  }

  .clickable-row:hover {
    background: #ebf8ff;
  }

  .address-cell {
    max-width: 120px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .time-cell {
    white-space: nowrap;
    color: #718096;
    font-size: 0.75rem;
  }

  .delete-btn {
    background: transparent;
    color: #e53e3e;
    padding: 0.25rem 0.5rem;
    font-size: 1rem;
    line-height: 1;
    border-radius: 4px;
  }

  .delete-btn:hover {
    background: #fff5f5;
    color: #c53030;
  }

  .empty-state {
    text-align: center;
    padding: 2rem;
    color: #a0aec0;
    font-size: 0.9rem;
  }

  @media (max-width: 768px) {
    main {
      flex-direction: column;
    }
    .sidebar {
      width: 100%;
      height: 50%;
    }
    .map-wrapper {
      height: 50%;
    }
  }
</style>
