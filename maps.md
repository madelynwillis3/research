---
layout: default
title: Maps
permalink: /maps/
---

<style>
  .map-cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.5rem;
    margin: 1.5rem 0 2rem;
  }
  .map-card {
    display: flex;
    flex-direction: column;
    border: 1px solid #dfe3e8;
    border-radius: 12px;
    overflow: hidden;
    background: #fff;
    box-shadow: 0 6px 16px rgba(17, 24, 39, 0.08);
    color: inherit;
    text-decoration: none;
    transition: transform 0.15s ease, box-shadow 0.15s ease;
  }
  a.map-card:hover,
  a.map-card:focus {
    transform: translateY(-3px);
    box-shadow: 0 10px 22px rgba(17, 24, 39, 0.14);
    text-decoration: none;
  }
  .map-card img {
    width: 100%;
    height: 170px;
    object-fit: cover;
    display: block;
  }
  .map-card-body {
    padding: 1rem 1.1rem 1.2rem;
  }
  .map-card-body h3 {
    margin: 0 0 0.5rem;
    color: #157878;
    font-size: 1.1rem;
  }
  .map-card-body p {
    margin: 0;
    font-size: 0.92rem;
    color: #4b5563;
  }
  .map-card-link {
    display: inline-block;
    margin-top: 0.8rem;
    font-weight: 700;
    color: #157878;
  }
  .map-card.coming-soon {
    background: #f6f8fa;
    border-style: dashed;
  }
  .coming-soon-banner {
    height: 170px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(90deg, #1abc9c 0%, #157878 100%);
    color: #fff;
    font-size: 1.2rem;
    font-weight: 700;
    letter-spacing: 0.03em;
    opacity: 0.6;
  }
</style>

# Maps

Explore interactive maps from my research. Select a card to open a map.

<div class="map-cards">
  <a class="map-card" href="{{ '/perry-soil-map/' | relative_url }}">
    <img src="{{ '/images/UGA_grandfarm.jpeg' | relative_url }}" alt="UGA Grand Farm field site in Perry, Georgia">
    <div class="map-card-body">
      <h3>UGA Grand Farm Taxonomic and Chemical Soil Map</h3>
      <p>Pedon observations at UGA Grand Farm in Perry, Georgia, with kriged predictions of soil chemistry and texture and mapped soil series.</p>
      <span class="map-card-link">Open map →</span>
    </div>
  </a>

  <div class="map-card coming-soon">
    <div class="coming-soon-banner">Coming Soon</div>
    <div class="map-card-body">
      <h3>More Maps Coming Soon</h3>
      <p>New interactive maps from my Ph.D. research and other projects will be added here.</p>
    </div>
  </div>
</div>
