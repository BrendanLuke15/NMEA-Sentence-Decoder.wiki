# Welcome to the NMEA-Sentence-Decoder wiki!

This project provides a tool to translate raw GNSS outputs (NMEA Sentences) to CSV, GPX, or KML file formats.

## Current Status:
<ul>
  <li>Accepts .txt or raw text inputs (no input checks)</li>
  <li>CSV return (default):
    <ul>
      <li>Time & Date (yyyy-mm-ddThh:mm:ss.ssZ)</li>
      <li>Validity (GGA Fix Quality & RMC Receiver Warning)</li>
      <li>Position (Lat (geodetic), Long, Alt (ASL), Cartesian (ECEF), Geoid Separation)</li>
      <li>Dilution of Precision (PDOP, HDOP, VDOP)</li>
      <li>Ground Track (true & magnetic) & Speed (knots)</li>
    </ul>
  </li>
  <li>GPX return:
    <ul>
      <li>Time & Date (yyyy-mm-ddThh:mm:ss.ssZ)</li>
      <li>Position (Lat (geodetic), Long, Alt (ASL))</li>
    </ul>
  </li>
  <li>KML return:
    <ul>
      <li><i>work in progress</i></li>
    </ul>
  </li>
</ul>

## Future Work:
<ul>
  <li>UI:
    <ul>
      <li><i>work in progress</i></li>
    </ul>
  </li>
  <li>CSV (low priority):
    <ul>
      <li>Information about satellites</li>
      <li>Distance</li>
      <li>Elevation Gain/Loss</li>
    </ul>
  </li>
  <li>GPX (low priority):
    <ul>
      <li>Track, speed, distance</li>
    </ul>
  </li>
  <li>KML (<b>high priority</b>):
    <ul>
      <li>3D paths (w/ & w/o extended to ground, ground track)</li>
      <li>Ground Speed, ground track, distance(?), time elapsed(?)</li>
      <li>Cameras & Animations</li>
      <li>Aviation Units (ft, kts)</li>
      <li>Customization (colours, thickness, etc) (<b>low priority</b>)</li>
    </ul>
  </li>
</ul>


