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
      <li>Ground Track (true) & Speed (knots)</li>
    </ul>
  </li>
  <li>GPX return:
    <ul>
      <li>Time & Date (yyyy-mm-ddThh:mm:ss.ssZ)</li>
      <li>Position (Lat (geodetic), Long, Alt (ASL))</li>
    </ul>
  </li>
</ul>

## Future Work:



