Comic-Con Parking System — ER Diagram Design


The system is designed to:

Track vehicles entering the parking facility
Identify vehicle categories (Bike, Car, SUV, EV, etc.)
Assign parking spots based on availability
Manage parking zones and levels
Support reserved parking categories (VIP, Staff, Exhibitor, Cosplayer, EV Charging)
Record entry and exit timestamps
Generate parking tickets
Track parking sessions
Calculate parking charges
Record payment details
Monitor currently parked vehicles



vehicles [icon: car, color: blue] {
  vehicle_id INT SERIAL (PK)
  vehicle_name VARCHAR(50)
  vehicle_category_id (FK)
}

vehicle_categories [icon: cars  , color: blue] {
  vehicle_categories_id INT SERIAL (PK)
  vehicle_categories_name VARCHAR(40)
  description TEXT
}

parking_spots [icon: parking] {
  parking_spot_id INT SERIAL (PK)
  spot_number INT
  status VARCHAR (30)
  parking_spot_category_id (FK)
  zone_id (FK)
}

parking_spot_categories [icon: categories] {
parking_spot_category_id INT SERIAL (PK)
category_name
price_per_hour
}

parking_zones [] {
  parking_zone_id INT SERIAL (PK)
  zone_name VARCHAR(50)
  level_number
}

parking_sessions [icon: message-circle, color: green] {
  parking_session_id INT SERIAL (PK)
  parking_spot_id (FK)
  vehicle_id (FK)
  entry_time timestamp
  exit_time timestamp
  session_status VARCHAR(30)
}

parking_tickets [icon: ticket, color: green] {
  ticket_id INT SERIAL (PK)
  ticket_number VARCHAR(50)
  issue_time timestamp
  session_id (FK)
}

payments [icon: money, color: yellow] {
  payment_id INT SERIAL (PK)
  session_id (FK)
  amount DECIMAL(10, 2)
  payment_status VARCHAR(30)
  payment_time timestamp
  payment_method VARCHAR(30)
}

vehicle_categories.vehicle_categories_id < vehicles.vehicle_category_id

parking_spot_categories.parking_spot_category_id < parking_spots.parking_spot_category_id

parking_zones.parking_zone_id < parking_spots.zone_id

vehicles.vehicle_id < parking_sessions.vehicle_id

parking_spots.parking_spot_id < parking_sessions.parking_spot_id

parking_sessions.parking_session_id < parking_tickets.session_id

parking_sessions.parking_session_id < payments.session_id
