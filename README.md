-- ============================================================
-- 1. ROLES TABLE
-- ============================================================
CREATE TABLE Roles (
    RoleID INT PRIMARY KEY,
    RoleName VARCHAR(50) NOT NULL UNIQUE
);

INSERT INTO Roles (RoleID, RoleName) VALUES
(1, 'Admin'),
(2, 'Customer'),
(3, 'Guest');

-- ============================================================
-- 2. USERS TABLE
-- ============================================================
CREATE TABLE Users (
    UserID INT IDENTITY(1,1) PRIMARY KEY,
    RoleID INT NOT NULL CONSTRAINT FK_User_Role FOREIGN KEY REFERENCES Roles(RoleID),
    FirstName NVARCHAR(100) NOT NULL,
    LastName NVARCHAR(100) NOT NULL,
    UserAge INT,
    Username VARCHAR(100) NOT NULL UNIQUE,
    Password VARCHAR(255) NOT NULL, -- Plain text (no hashing)
    Email VARCHAR(255) UNIQUE,
    AccountCreatedDate DATETIME NOT NULL DEFAULT GETDATE()
);

-- Seed Admin and sample Customer
INSERT INTO Users (RoleID, FirstName, LastName, UserAge, Username, Password, Email)
VALUES
(1, N'System', N'Admin', 35, 'admin', 'admin123', 'admin@theater.com'),
(2, N'Mister', N'Use', 25, 'tttest', 'aabbcc1919', 'incog@email.com');

-- ============================================================
-- 3. SCREENING TABLE
-- ============================================================
CREATE TABLE TBL_SCREENING (
    ScreeningID INT PRIMARY KEY IDENTITY(1,1),
    MovieTitle NVARCHAR(255) NOT NULL,
    ShowTime DATETIME NOT NULL,
    TicketPrice DECIMAL(10,2) NOT NULL DEFAULT 12.50,
    ScreenName NVARCHAR(100) NOT NULL,
    TotalRows INT NOT NULL DEFAULT 8,
    SeatsPerRow INT NOT NULL DEFAULT 10,
    ScreeningStatus NVARCHAR(50) NOT NULL DEFAULT 'Available',
    CONSTRAINT UQ_Screening_ShowTime UNIQUE (ScreenName, ShowTime)
);

-- Seed 2 movies
INSERT INTO TBL_SCREENING (MovieTitle, ShowTime, TicketPrice, ScreenName, ScreeningStatus)
VALUES
('Les Misérables', '2026-02-14 19:30:00', 650.00, 'Main Hall 1', 'Available'),
('Aladdin', '2025-12-25 21:00:00', 500.00, 'Main Hall 2', 'Not Available');

-- ============================================================
-- 4. SEAT TABLE
-- ============================================================
CREATE TABLE TBL_SEAT (
    SeatID INT PRIMARY KEY IDENTITY(1,1),
    SeatIdentifier NVARCHAR(10) NOT NULL UNIQUE
);

-- Generate 80 seats (A-1 to H-10)
WITH Rows_CTE (RowLabel) AS (
    SELECT CHAR(ASCII('A') + n)
    FROM (SELECT TOP 8 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) - 1 AS n FROM sys.all_columns) AS numbers
),
Seats_CTE (SeatNum) AS (
    SELECT n + 1
    FROM (SELECT TOP 10 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) - 1 AS n FROM sys.all_columns) AS numbers
)
INSERT INTO TBL_SEAT (SeatIdentifier)
SELECT R.RowLabel + '-' + CAST(S.SeatNum AS VARCHAR(2))
FROM Rows_CTE R
CROSS JOIN Seats_CTE S;

-- ============================================================
-- 5. RESERVATION TABLE
-- ============================================================
CREATE TABLE TBL_RESERVATION (
    ReservationID INT PRIMARY KEY IDENTITY(1,1),
    ScreeningID INT NOT NULL,
    SeatID INT NOT NULL,
    UserID INT NULL, -- NULL allowed for Guest reservations
    TicketID UNIQUEIDENTIFIER NOT NULL DEFAULT NEWID(), -- Ticket for Guests/Customers
    BookingTime DATETIME NOT NULL DEFAULT GETDATE(),
    ReservationStatus NVARCHAR(50) NOT NULL DEFAULT 'Confirmed',

    CONSTRAINT FK_Reservation_Screening FOREIGN KEY (ScreeningID) REFERENCES TBL_SCREENING(ScreeningID),
    CONSTRAINT FK_Reservation_Seat FOREIGN KEY (SeatID) REFERENCES TBL_SEAT(SeatID),
    CONSTRAINT FK_Reservation_User FOREIGN KEY (UserID) REFERENCES Users(UserID),
    CONSTRAINT UQ_Screening_Seat UNIQUE (ScreeningID, SeatID)
);

-- Sample reservations for Les Misérables
DECLARE @ScreeningOneID INT = (SELECT ScreeningID FROM TBL_SCREENING WHERE MovieTitle = 'Les Misérables');

INSERT INTO TBL_RESERVATION (ScreeningID, SeatID, UserID, ReservationStatus)
SELECT @ScreeningOneID, S.SeatID, 2, 'Confirmed'
FROM TBL_SEAT S
WHERE S.SeatIdentifier IN ('A-4','A-5','B-1','B-2','B-3','C-9','C-10','D-6','E-7','E-8');




USE PlayHouseDB;
GO

-- 1. CLEAR EXISTING DATA (To prevent conflicts with new logic)
DELETE FROM TBL_RESERVATION;
DELETE FROM TBL_SEAT;

-- 2. UPDATE SEATS (2 Rows, 5 Columns = 10 Seats)
-- We manually insert them to be precise
INSERT INTO TBL_SEAT (SeatIdentifier) VALUES 
('A-1'), ('A-2'), ('A-3'), ('A-4'), ('A-5'),
('B-1'), ('B-2'), ('B-3'), ('B-4'), ('B-5');

-- 3. ADD THE 3RD MOVIE
-- We check if it exists first, if not, we insert it.
IF NOT EXISTS (SELECT * FROM TBL_SCREENING WHERE MovieTitle = 'The Phantom of the Opera')
BEGIN
    INSERT INTO TBL_SCREENING (MovieTitle, ShowTime, TicketPrice, ScreenName, ScreeningStatus)
    VALUES ('The Phantom of the Opera', '2026-05-20 18:00:00', 700.00, 'Grand Hall', 'Available');
END

-- Verify Data
SELECT * FROM TBL_SCREENING;
SELECT * FROM TBL_SEAT;

USE PlayHouseDB;
GO

-- Create a table to store global system settings
CREATE TABLE TBL_CONFIG (
    ConfigKey VARCHAR(50) PRIMARY KEY,
    ConfigValue NVARCHAR(255) NOT NULL
);

-- Insert the initial key for the active movie, defaulting to ScreeningID 1 (or the ID of the first movie)
INSERT INTO TBL_CONFIG (ConfigKey, ConfigValue) VALUES
('ActiveScreeningID', '1');
