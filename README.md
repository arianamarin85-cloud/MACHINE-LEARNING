![Portada del proyecto](docs/portada_hotel.png)


## Objetivo y características del dataset

**Objetivo:** predecir si una reserva de hotel será cancelada.

| Reservas (filas) | Columnas | Hoteles |
|---|---|---|
| 119390 | 32 | 2: urbano ("City Hotel") y vacacional ("Resort Hotel") |

**Fuentes:** [Hotel booking demand en Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) · [N. Antonio, A. de Almeida y L. Nunes, *Data in Brief* 22 (2019), 41–49](https://www.sciencedirect.com/science/article/pii/S2352340918315191)

## Descripción de variables

### Hotel y llegada

| Variable | Registros non-null | Tipo |
|---|---|---|
| "hotel" | 119390 | "str" |
| "lead_time" | 119390 | "int64" |
| "arrival_date_year" | 119390 | "int64" |
| "arrival_date_month" | 119390 | "str" |
| "arrival_date_week_number" | 119390 | "int64" |
| "arrival_date_day_of_month" | 119390 | "int64" |

### Estancia y huéspedes

| Variable | Registros non-null | Tipo |
|---|---|---|
| "stays_in_weekend_nights" | 119390 | "int64" |
| "stays_in_week_nights" | 119390 | "int64" |
| "adults" | 119390 | "int64" |
| "children" | 119386 | "float64" |
| "babies" | 119390 | "int64" |
| "meal" | 119390 | "str" |

### Cliente

| Variable | Registros non-null | Tipo |
|---|---|---|
| "country" | 118902 | "str" |
| "is_repeated_guest" | 119390 | "int64" |
| "previous_cancellations" | 119390 | "int64" |
| "previous_bookings_not_canceled" | 119390 | "int64" |
| "customer_type" | 119390 | "str" |

### Comercialización y precio

| Variable | Registros non-null | Tipo |
|---|---|---|
| "market_segment" | 119390 | "str" |
| "distribution_channel" | 119390 | "str" |
| "agent" | 103050 | "float64" |
| "company" | 6797 | "float64" |
| "deposit_type" | 119390 | "str" |
| "adr" | 119390 | "float64" |

### Habitación y peticiones

| Variable | Registros non-null | Tipo |
|---|---|---|
| "reserved_room_type" | 119390 | "str" |
| "assigned_room_type" | 119390 | "str" |
| "booking_changes" | 119390 | "int64" |
| "days_in_waiting_list" | 119390 | "int64" |
| "required_car_parking_spaces" | 119390 | "int64" |
| "total_of_special_requests" | 119390 | "int64" |

### Cancelación y estado

| Variable | Registros non-null | Tipo |
|---|---|---|
| "is_canceled" (target) | 119390 | "int64" |
| "reservation_status" | 119390 | "str" |
| "reservation_status_date" | 119390 | "str" |

## Estadísticos: variables cuantitativas

| Variable | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| "is_canceled" (target) | 119390 | 0.37 | 0.48 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 |
| "lead_time" | 119390 | 104.01 | 106.86 | 0.00 | 18.00 | 69.00 | 160.00 | 737.00 |
| "arrival_date_year" | 119390 | 2016.16 | 0.71 | 2015.00 | 2016.00 | 2016.00 | 2017.00 | 2017.00 |
| "arrival_date_week_number" | 119390 | 27.17 | 13.61 | 1.00 | 16.00 | 28.00 | 38.00 | 53.00 |
| "arrival_date_day_of_month" | 119390 | 15.80 | 8.78 | 1.00 | 8.00 | 16.00 | 23.00 | 31.00 |
| "stays_in_weekend_nights" | 119390 | 0.93 | 1.00 | 0.00 | 0.00 | 1.00 | 2.00 | 19.00 |
| "stays_in_week_nights" | 119390 | 2.50 | 1.91 | 0.00 | 1.00 | 2.00 | 3.00 | 50.00 |
| "adults" | 119390 | 1.86 | 0.58 | 0.00 | 2.00 | 2.00 | 2.00 | 55.00 |
| "children" | 119386 | 0.10 | 0.40 | 0.00 | 0.00 | 0.00 | 0.00 | 10.00 |
| "babies" | 119390 | 0.01 | 0.10 | 0.00 | 0.00 | 0.00 | 0.00 | 10.00 |
| "is_repeated_guest" | 119390 | 0.03 | 0.18 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 |
| "previous_cancellations" | 119390 | 0.09 | 0.84 | 0.00 | 0.00 | 0.00 | 0.00 | 26.00 |
| "previous_bookings_not_canceled" | 119390 | 0.14 | 1.50 | 0.00 | 0.00 | 0.00 | 0.00 | 72.00 |
| "booking_changes" | 119390 | 0.22 | 0.65 | 0.00 | 0.00 | 0.00 | 0.00 | 21.00 |
| "agent" | 103050 | 86.69 | 110.77 | 1.00 | 9.00 | 14.00 | 229.00 | 535.00 |
| "company" | 6797 | 189.27 | 131.66 | 6.00 | 62.00 | 179.00 | 270.00 | 543.00 |
| "days_in_waiting_list" | 119390 | 2.32 | 17.59 | 0.00 | 0.00 | 0.00 | 0.00 | 391.00 |
| "adr" | 119390 | 101.83 | 50.54 | -6.38 | 69.29 | 94.58 | 126.00 | 5400.00 |
| "required_car_parking_spaces" | 119390 | 0.06 | 0.25 | 0.00 | 0.00 | 0.00 | 0.00 | 8.00 |
| "total_of_special_requests" | 119390 | 0.57 | 0.79 | 0.00 | 0.00 | 0.00 | 1.00 | 5.00 |

Resultado de df.describe(include="all").

## Estadísticos: variables cualitativas

| Variable | count | unique | top | freq |
|---|---|---|---|---|
| "hotel" | 119390 | 2 | "City Hotel" | 79330 |
| "arrival_date_month" | 119390 | 12 | "August" | 13877 |
| "meal" | 119390 | 5 | "BB" | 92310 |
| "country" | 118902 | 177 | "PRT" | 48590 |
| "market_segment" | 119390 | 8 | "Online TA" | 56477 |
| "distribution_channel" | 119390 | 5 | "TA/TO" | 97870 |
| "reserved_room_type" | 119390 | 10 | "A" | 85994 |
| "assigned_room_type" | 119390 | 12 | "A" | 74053 |
| "deposit_type" | 119390 | 3 | "No Deposit" | 104641 |
| "customer_type" | 119390 | 4 | "Transient" | 89613 |
| "reservation_status" | 119390 | 3 | "Check-Out" | 75166 |
| "reservation_status_date" | 119390 | 926 | "2015-10-21" | 1461 |

Resultado de df.describe(include="all").