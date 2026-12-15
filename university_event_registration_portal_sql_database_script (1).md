CREATE DATABASE IF NOT EXISTS university_events;
USE university_events;

DROP TABLE IF EXISTS Registrations;
DROP TABLE IF EXISTS Events;
DROP TABLE IF EXISTS Students;
DROP TABLE IF EXISTS Venues;
DROP TABLE IF EXISTS Societies;

CREATE TABLE Societies (
    society_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(120) NOT NULL UNIQUE,
    president_email VARCHAR(150) NOT NULL
);

CREATE TABLE Venues (
    venue_id INT AUTO_INCREMENT PRIMARY KEY,
    venue_name VARCHAR(120) NOT NULL,
    capacity INT NOT NULL,
    CONSTRAINT chk_venue_capacity CHECK (capacity > 0)
);

CREATE TABLE Students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    roll_no VARCHAR(40) NOT NULL UNIQUE,
    name VARCHAR(120) NOT NULL,
    department VARCHAR(120) NOT NULL,
    email VARCHAR(150) NOT NULL
);

CREATE TABLE Events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    society_id INT NOT NULL,
    venue_id INT NOT NULL,
    title VARCHAR(180) NOT NULL,
    event_date DATE NOT NULL,
    start_time TIME NOT NULL,
    max_seats INT NOT NULL,
    reg_deadline DATE NOT NULL,
    CONSTRAINT fk_events_society FOREIGN KEY (society_id) REFERENCES Societies(society_id) ON DELETE RESTRICT,
    CONSTRAINT fk_events_venue FOREIGN KEY (venue_id) REFERENCES Venues(venue_id) ON DELETE RESTRICT,
    CONSTRAINT chk_event_deadline CHECK (reg_deadline <= event_date),
    CONSTRAINT chk_event_seats CHECK (max_seats > 0)
);

CREATE TABLE Registrations (
    event_id INT NOT NULL,
    student_id INT NOT NULL,
    reg_date DATE NOT NULL,
    attended BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (event_id, student_id),
    CONSTRAINT fk_reg_event FOREIGN KEY (event_id) REFERENCES Events(event_id) ON DELETE CASCADE,
    CONSTRAINT fk_reg_student FOREIGN KEY (student_id) REFERENCES Students(student_id) ON DELETE CASCADE
);

-- Seed Data: Societies
INSERT INTO Societies (society_id, name, president_email)
VALUES
(1, 'Sports Society', 'sports@gmail.com'),
(2, 'Computer Society', 'computer@gmail.com'),
(3, 'Literary Society', 'literary@gmail.com'),
(4, 'Science Society', 'science@gmail.com'),
(5, 'Arts Society', 'arts@gmail.com'),
(6, 'Music Society', 'music@gmail.com'),
(7, 'Debate Society', 'debate@gmail.com'),
(8, 'Photography Society', 'photo@gmail.com'),
(9, 'Business Society', 'business@gmail.com'),
(10, 'Social Welfare Society', 'welfare@gmail.com');

-- Seed Data: Venues
INSERT INTO Venues (venue_id, venue_name, capacity)
VALUES
(1, 'Main Auditorium', 200),
(2, 'Seminar Hall', 100),
(3, 'Computer Lab', 50),
(4, 'Sports Ground', 300),
(5, 'Conference Room', 80),
(6, 'Library Hall', 60),
(7, 'Science Lab', 40),
(8, 'Arts Hall', 120),
(9, 'Media Room', 70),
(10, 'Open Air Stage', 250);

-- Seed Data: Students
INSERT INTO Students (student_id, roll_no, name, department, email)
VALUES
(1, 'BSCS-001', 'Ali Ahmed', 'Computer Science', 'ali@gmail.com'),
(2, 'BSCS-002', 'Sara Khan', 'Computer Science', 'sara@gmail.com'),
(3, 'BSIT-003', 'Ahmed Raza', 'Information Technology', 'ahmed@gmail.com'),
(4, 'BBA-004', 'Ayesha Noor', 'Business Administration', 'ayesha@gmail.com'),
(5, 'BSCS-005', 'Hooria Ijaz', 'Computer Science', 'hooria@gmail.com'),
(6, 'BSE-006', 'Usman Ali', 'Software Engineering', 'usman@gmail.com'),
(7, 'BSIT-007', 'Fatima Noor', 'Information Technology', 'fatima@gmail.com'),
(8, 'BBA-008', 'Hamza Khan', 'Business Administration', 'hamza@gmail.com'),
(9, 'BSE-009', 'Zain Ahmed', 'Software Engineering', 'zain@gmail.com'),
(10, 'BSCS-010', 'Maham Ali', 'Computer Science', 'maham@gmail.com');

-- Seed Data: Events
INSERT INTO Events (event_id, society_id, venue_id, title, event_date, start_time, max_seats, reg_deadline)
VALUES
(1, 1, 1, 'Annual Sports Competition', '2027-01-10', '10:00:00', 150, '2027-01-05'),
(2, 2, 3, 'Web Development Workshop', '2027-01-12', '09:00:00', 40, '2027-01-08'),
(3, 3, 2, 'English Speech Competition', '2027-01-15', '11:00:00', 80, '2027-01-10'),
(4, 4, 1, 'Science Exhibition', '2027-01-18', '10:00:00', 180, '2027-01-13'),
(5, 2, 3, 'Technology Seminar', '2027-01-20', '12:00:00', 45, '2027-01-15'),
(6, 5, 8, 'Art Competition', '2027-01-22', '10:00:00', 100, '2027-01-18'),
(7, 6, 10, 'Music Festival', '2027-01-24', '11:00:00', 200, '2027-01-20'),
(8, 7, 5, 'Debate Competition', '2027-01-26', '09:00:00', 70, '2027-01-22'),
(9, 8, 9, 'Photography Exhibition', '2027-01-28', '12:00:00', 60, '2027-01-24'),
(10, 9, 6, 'Business Seminar', '2027-01-30', '10:00:00', 50, '2027-01-26');

-- Seed Data: Registrations
INSERT INTO Registrations (event_id, student_id, reg_date, attended)
VALUES
(1, 1, '2027-01-02', TRUE),
(2, 1, '2027-01-03', TRUE),
(3, 1, '2027-01-04', TRUE),
(4, 1, '2027-01-05', TRUE),
(5, 1, '2027-01-06', FALSE),
(6, 2, '2027-01-05', TRUE),
(7, 2, '2027-01-06', FALSE),
(1, 3, '2027-01-03', FALSE),
(2, 3, '2027-01-04', TRUE),
(3, 4, '2027-01-05', FALSE),
(4, 4, '2027-01-06', FALSE),
(5, 5, '2027-01-07', TRUE),
(6, 5, '2027-01-08', FALSE),
(7, 6, '2027-01-09', TRUE),
(8, 6, '2027-01-10', FALSE),
(9, 7, '2027-01-11', TRUE),
(10, 8, '2027-01-12', FALSE),
(1, 9, '2027-01-13', TRUE),
(2, 10, '2027-01-14', TRUE);

-- Stored Procedure: Register student only if seats remain and before deadline
DELIMITER //
CREATE PROCEDURE RegisterStudentIfSeatsAvailable(
    IN p_event_id INT,
    IN p_student_id INT,
    IN p_reg_date DATE
)
BEGIN
    DECLARE v_max_seats INT;
    DECLARE v_reg_count INT;
    DECLARE v_deadline DATE;

    START TRANSACTION;

    SELECT max_seats, reg_deadline
      INTO v_max_seats, v_deadline
      FROM Events
     WHERE event_id = p_event_id
     FOR UPDATE;

    IF v_max_seats IS NULL THEN
        ROLLBACK;
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Event does not exist.';
    END IF;

    IF p_reg_date > v_deadline THEN
        ROLLBACK;
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Registration deadline has passed.';
    END IF;

    SELECT COUNT(*)
      INTO v_reg_count
      FROM Registrations
     WHERE event_id = p_event_id;

    IF v_reg_count >= v_max_seats THEN
        ROLLBACK;
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No remaining seats available for this event.';
    END IF;

    INSERT INTO Registrations (event_id, student_id, reg_date, attended)
    VALUES (p_event_id, p_student_id, p_reg_date, FALSE);

    COMMIT;
END //
DELIMITER ;

-- Composite Index on (event_date, venue_id)
CREATE INDEX idx_events_date_venue ON Events (event_date, venue_id);