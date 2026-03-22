# Step 2 → Define Non-Functional Requirements

## Goal
Define quality expectations for Delivery Logistics

## Performance Requirements

### Route Calculation
- **Batch Processing:** Routes calculated *before* shift starts.
- **latency:** 10-15 mins to optimize thousands of routes (Batch job).
- **Re-route:** < 10s if driver skips a stop.

### Scanning Scanning
- **Barcode Scan:** < 100ms (Local on device).
- **Validation:** < 1s.

## Scalability

### Volume
- **Peak:** Christmas/Prime Day (10x volume).
- **Concurrency:** Shifts start in waves (e.g., 8 AM wave). 10,000 drivers scanning simultaneously.

## Availability

### Uptime
- **Target:** 99.9%.
- **Degradation:** If Routing Engine is down, provide List View. Driver can manually pick next stop.

## Reliability

### Proof of Delivery
- **Photo Upload:** Must enable background retry. Never lose a POD photo.
- **Geo-Matching:** Ensure scan happened AT the coordinates (Prevent theft/lazy delivery).

## Consistency

### Package State
- **Eventual Consistency:** Acceptable for Tracking UI.
- **Strong Consistency:** For "Chain of Custody". (When driver scans pickup, they are legally responsible).

## Efficiency

### Route Efficiency
- Algorithms must account for:
  - Right-hand turns (Faster).
  - Traffic patterns.
  - Apartment vs House (Service time 5 mins vs 1 min).
  - **SLA:** Minimize total distance traveled.

## Output Checklist

✔ **Batch Processing:** Route calculation is a pre-computation step  
✔ **Peak:** Holiday seasonality (Prime Day)  
✔ **Reliability:** Geo-matching validation for scans  
✔ **Efficiency:** Specific routing constraints (Right turns, Service time)
