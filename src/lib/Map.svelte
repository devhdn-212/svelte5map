<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import L from "leaflet";
  import "leaflet/dist/leaflet.css";

  let { coordinates = $bindable(), address = $bindable() } = $props<{
    coordinates: { lat: number; lng: number } | null;
    address: string;
  }>();

  let mapElement: HTMLElement;
  let map: L.Map;
  let marker: L.Marker | null = null;

  onMount(() => {
    if (map) return;

    // Default to Jakarta
    map = L.map(mapElement).setView([-6.2, 106.816666], 13);

    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
      attribution:
        '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
    }).addTo(map);

    map.on("click", async (e: L.LeafletMouseEvent) => {
      const { lat, lng } = e.latlng;
      coordinates = { lat, lng };

      updateMarker(lat, lng);

      // Reverse Geocoding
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
    });

    return () => {
      map.remove();
    };
  });

  function updateMarker(lat: number, lng: number) {
    if (!map) return;

    if (marker) {
      marker.setLatLng([lat, lng]);
    } else {
      marker = L.marker([lat, lng]).addTo(map);
    }

    // Optional: Don't always flyTo on click to avoid jitter,
    // but user asked for "show coordinates", so marker is good.
  }

  $effect(() => {
    // React to external coordinate changes (e.g. from Search or Input)
    if (map && coordinates) {
      // Check if we are already very close to these coordinates to avoid jitter from click->update cycle
      // But if the update comes from outside (Input), we MUST move.
      // The 'click' event updates 'coordinates' immediately.
      // So this effect runs. We setView to where we just clicked.
      // This is fine, it centers the click.

      map.setView([coordinates.lat, coordinates.lng], 16, { animate: true });
      updateMarker(coordinates.lat, coordinates.lng);
    }
  });
</script>

<div bind:this={mapElement} class="map-container"></div>

<style>
  .map-container {
    width: 100%;
    height: 100%;
    z-index: 1;
  }
</style>
