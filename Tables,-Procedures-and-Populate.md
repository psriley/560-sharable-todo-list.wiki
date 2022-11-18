IF SCHEMA_ID(N'ToDone') IS NULL
	EXEC(N'CREATE SCHEMA [ToDone];');
GO

Drop Table If Exists ToDone.GroupUser;
Drop Table If Exists ToDone.Groups;
Drop Table If Exists ToDone.TaskComment;
Drop Table If Exists ToDone.Task;
Drop Table If Exists ToDone.PrivacyLevel;
Drop Table If Exists ToDone.FriendsUser;
Drop Table If Exists ToDone.Users;


Create Table ToDone.PrivacyLevel
(
	PrivacyID Int Primary Key,
	PrivacyType NVarChar(64) Not Null
);

Go

Create Table ToDone.Users
(
	UserID Int Identity(1, 1) Primary Key,
	DisplayName	NVarChar(32) Unique Not Null,
	PasswordHash NVarChar(256) Not Null,
	FirstName NVarChar(32) Not Null,
	LastName NVarChar(32) Not Null,
	IsAdmin Bit	Not Null

	Unique 
	(
		FirstName,
		LastName
	)
);

Go

Create Table ToDone.FriendsUser
(
	User1 Int Foreign Key References ToDone.Users(UserID),
	User2 Int Foreign Key References ToDone.Users(UserID)

	Primary Key
	(
		User1,
		User2
	)
);

Create Table ToDone.Task
(
	TaskID Int Identity(1, 1) Primary Key,
	CreatedByID Int Foreign Key References ToDone.Users(UserID),
	ClaimedByID Int Default 0,
	Title NVarChar(64) Not Null,
	[Description] NVarChar(1024) Not Null,
	DueDate DateTimeOffset,
	CompletedOn DateTimeOffset,
	PrivacyLevel Int Foreign Key References ToDone.PrivacyLevel(PrivacyID),
	IsClaimable Bit Not Null Default 0,
	IsActive Bit Not Null Default 1
);

Go

Create Table ToDone.TaskComment
(
	CommentID Int Identity(1,1) Primary Key,
	TaskID Int Foreign Key References ToDone.Task(TaskID),
	Comment NVarChar(256) Not Null
);

Go

Create Table ToDone.Groups
(
	GroupID Int Identity(1,1) Primary Key,
	Title NVarChar(64) Unique Not Null,
	[Description] NVarChar(256) Not Null	
);

Go

Create Table ToDone.GroupUser
(
	UserID Int Foreign Key References ToDone.Users(UserID),
	GroupID Int Foreign Key References ToDone.Groups(GroupID)

	Primary Key(
		UserID,
		GroupID
	)
);

Go



CREATE OR ALTER PROCEDURE ToDone.CreateUser
	@DisplayName NVARCHAR(32),
	@PasswordHash NVarChar(32),
	@FirstName NVarChar(32),
	@LastName NVarChar(32),
	@IsAdmin BIT,
	@UserID INT OUTPUT
AS

INSERT ToDone.Users(DisplayName, PasswordHash, FirstName, LastName, IsAdmin)
VALUES(@DisplayName, @PasswordHash, @FirstName, @LastName, @IsAdmin)

SET @UserID = SCOPE_IDENTITY();
GO

DECLARE @UserID INT
Exec ToDone.CreateUser N'Test User 1', N'Hashed Password', N'Test', N'User1', 1, @UserID
GO

CREATE OR ALTER PROCEDURE ToDone.FetchUsersFriends
	@UserID INT
AS
SELECT U.UserID, U.PasswordHash, U.DisplayName, U.FirstName, U.LastName, U.IsAdmin
FROM ToDone.Users U
INNER JOIN ToDone.FriendsUser F ON (F.User1 = @UserID AND F.User2 = U.UserID) OR (F.User2 = @UserID AND F.User1 = U.UserID)
GO

Exec ToDone.FetchUsersFriends 4;
GO

CREATE OR ALTER PROCEDURE ToDone.GetUser
	@DisplayName NVarChar(32)
AS
SELECT *
FROM ToDone.Users U
Where U.DisplayName = @DisplayName
GO

Exec ToDone.GetUser N'Christian Berard'
GO

CREATE OR ALTER PROCEDURE ToDone.FetchUsers
AS
SELECT *
FROM ToDone.Users
GO

Exec ToDone.FetchUsers
GO


CREATE OR ALTER PROCEDURE ToDone.FetchGroupsUsers
	@GroupID INT
AS
SELECT U.UserID, U.DisplayName, U.FirstName, U.LastName
FROM ToDone.GroupUser GU
INNER JOIN ToDone.Users U ON GU.UserID = U.UserID
WHERE @GroupID = GU.GroupID
GO

EXEC ToDone.FetchGroupsUsers 1
GO

CREATE OR ALTER PROCEDURE ToDone.FetchUsersGroups
	@UserID INT
AS
SELECT G.GroupID, G.Title, G.[Description]
FROM ToDone.Groups G
INNER JOIN ToDone.GroupUser GU ON GU.UserID = @UserID
GO

Exec ToDone.FetchUsersGroups 2
GO

CREATE OR ALTER PROCEDURE ToDone.FetchGroups
AS
SELECT *
FROM ToDone.Groups
GO

Exec ToDone.FetchGroups
Go


CREATE OR ALTER PROCEDURE ToDone.GetGroup
	@GroupID INT
AS 
SELECT *
FROM ToDone.Groups G
WHERE G.GroupID = @GroupID
GO

Exec ToDone.GetGroup 1
GO

CREATE OR ALTER PROCEDURE ToDone.JoinGroup
	@UserID INT,
	@GroupID INT
AS
INSERT ToDone.GroupUser (UserID, GroupID)
VALUES (@UserID, @GroupID)
GO

Exec ToDone.JoinGroup 1, 1
SELECT *
FROM ToDone.GroupUser
GO

CREATE OR ALTER PROCEDURE ToDone.LeaveGroup
	@UserID INT,
	@GroupID INT
AS
DELETE 
FROM ToDone.GroupUser
WHERE UserID = @UserID AND GroupID = @GroupID
GO

Exec ToDone.LeaveGroup 1, 1
SELECT *
FROM ToDone.GroupUser
GO

CREATE OR ALTER PROCEDURE ToDone.CreateTask
	@CreatedByID INT,
	@Title NVarChar(64),
	@Description NVarChar(256),
	@DueDate Date = '3000-01-01',
	@PrivacyLevel Int,
	@IsClaimable Bit = 0,
	@TaskID INT OUTPUT
AS
INSERT ToDone.Task(CreatedByID, Title, [Description], DueDate, PrivacyLevel, IsClaimable)
VALUES(@CreatedByID, @Title, @Description, @DueDate, @PrivacyLevel, @IsClaimable);
SET @TaskID = SCOPE_IDENTITY();
GO

DECLARE @TaskID INT
Exec ToDone.CreateTask 1, N'SP Created Task', N'This task was created using a stored procedure with due date and completely public', '2022-11-17', 4, 0, @TaskID
Go

SELECT * 
FROM ToDone.Task
GO

CREATE OR ALTER PROCEDURE ToDone.ClaimTask
	@TaskID INT,
	@ClaimedByID INT
AS
UPDATE ToDone.Task
SET ClaimedByID = @ClaimedByID,
PrivacyLevel = 1
WHERE TaskID = @TaskID
GO

Exec ToDone.ClaimTask 3, 2
Select * 
From ToDone.Task
GO

CREATE OR ALTER PROCEDURE ToDone.FetchUserTasks
	@UserID INT
AS

SELECT *
FROM ToDone.Task T
WHERE CreatedByID = @UserID OR ClaimedByID = @UserID

GO

Exec ToDone.FetchUserTasks 2
Go


CREATE OR ALTER PROCEDURE ToDone.FetchTasks
AS
SELECT *
FROM ToDone.Task T
GO

Exec ToDone.FetchTasks
GO

CREATE OR ALTER PROCEDURE ToDone.CompleteTask
	@TaskID INT,
	@UserID INT
AS
IF (((SELECT CreatedByID FROM ToDone.Task WHERE TaskID = @TaskID) = @UserID)
OR (SELECT U.IsAdmin FROM ToDone.Users U WHERE UserID = @UserID) = 1)
UPDATE ToDone.Task
SET CompletedOn = SYSDATETIMEOFFSET()
WHERE TaskID = @TaskID
GO

Exec ToDone.CompleteTask 3, 1
SELECT * FROM ToDone.Task
GO

CREATE OR ALTER PROCEDURE ToDone.DeleteTask
	@TaskID INT,
	@UserID INT
AS
IF (((SELECT CreatedByID FROM ToDone.Task WHERE TaskID = @TaskID) = @UserID) OR (SELECT U.IsAdmin FROM ToDone.Users U WHERE UserID = @UserID) = 1)
UPDATE ToDone.Task
SET IsActive = 0
WHERE TaskID = @TaskID
GO

Exec ToDone.DeleteTask 3, 1
SELECT * FROM ToDone.Task
GO

CREATE OR ALTER PROCEDURE ToDone.CreateTaskComment
	@TaskID INT,
	@Comment NVarChar(256),
	@CommentID INT OUTPUT
AS
INSERT ToDone.TaskComment(TaskID, Comment)
VALUES(@TaskID, @Comment)

SET @CommentID = SCOPE_IDENTITY();
GO

DECLARE @CommentID INT
Exec ToDone.CreateTaskComment 3, N'Test comment using sp', @CommentID
SELECT * FROM ToDone.TaskComment
GO

CREATE OR ALTER PROCEDURE ToDone.AddFriend
	@UserID INT,
	@FriendID INT
AS
INSERT ToDone.FriendsUser(User1, User2)
VALUES(@UserID, @FriendID)
GO

Exec ToDone.AddFriend 3, 2
SELECT * FROM ToDone.FriendsUser
GO

CREATE OR ALTER PROCEDURE ToDone.RemoveFriend
	@UserID INT,
	@FriendID INT
AS
DELETE 
FROM ToDone.FriendsUser
WHERE ((User1 = @UserID AND User2 = @FriendID) OR (User2 = @UserID AND User1 = @FriendID))
GO

Exec ToDone.RemoveFriend 2, 3
SELECT * FROM ToDone.FriendsUser
GO




If ((Select Count(*) From ToDone.PrivacyLevel)<> 4) 

Insert ToDone.PrivacyLevel(PrivacyID, PrivacyType)
Values
(1, N'Creator and Claimer'),
(2, N'Creator, Claimer, and Friends'),
(3, N'Creator, Claimer, Group and Friends'),
(4, N'Public');

Go

Select * From ToDone.PrivacyLevel

Declare @Password NVarChar = N'Password';
If((Select Count(*) From ToDone.Users)<> 2)

Insert ToDone.Users(DisplayName, PasswordHash, FirstName, LastName, IsAdmin)
Values
(N'Peyton Riley', HASHBYTES('SHA2_256', @Password), N'Peyton', N'Riley', 0)

 
If((Select Count(*) From ToDone.Users)<> 3)
Insert ToDone.Users(DisplayName, PasswordHash, FirstName, LastName, IsAdmin)
Values
(N'Christian Berard', HASHBYTES('SHA2_256', @Password), N'Christian', N'Berard', 1)
Go

Select * From ToDone.Users

If((Select Count(*) From ToDone.Task) <> 2)
Insert ToDone.Task(CreatedByID, Title, [Description], DueDate, PrivacyLevel, IsClaimable)
Values
((Select U.UserID From ToDone.Users U Where U.DisplayName = N'Peyton Riley'), N'Peyton First Task!', N'This task is not claimable', SYSDATETIME(), 1, 0),
((Select U.UserID From ToDone.Users U Where U.DisplayName = N'Christian Berard'), N'Christian First Task!', N'This task is claimable', SYSDATETIME(), 1, 1)
Go

Select * From ToDone.Task

If((Select Count(*) From ToDone.TaskComment) <> 1)
Insert ToDone.TaskComment(TaskID, Comment)
Values
(1 /* passed in through c# */, N'Almost done with whatever Peyton task 1 is!')
Go

Select * From ToDone.TaskComment

If((Select Count(*) From ToDone.Groups) <> 1)
Insert ToDone.Groups(Title, [Description])
Values
(N'New Group', N'This is where I would put a description of the group.... IF I HAD ONE')
Go 

Select * From ToDone.Groups

IF((Select Count(*) From ToDone.FriendsUser) <> 1)
Insert ToDone.FriendsUser (User1, User2)
Values
((Select U.UserID From ToDone.Users U Where U.DisplayName = 'Peyton Riley'), (Select U.UserID From ToDone.Users U Where U.DisplayName = 'Christian Berard'))
Go

Select * From ToDone.FriendsUser

IF((Select Count(*) From ToDone.GroupUser) <> 1)
Insert ToDone.GroupUser(UserID, GroupID)
Values
((Select U.UserID From ToDone.Users U Where U.DisplayName = 'Christian Berard'), (Select G.GroupID From ToDone.Groups G Where G.Title = N'New Group'))
Go

Select * From ToDone.GroupUser