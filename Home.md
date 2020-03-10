Welcome to the CleanArchitectureWithDapper wiki!
These are database scripts. Hope you enjoy it.

### Course table script:
CREATE TABLE [dbo].[Course](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Name] [nvarchar](50) NULL,
	[Description] [nvarchar](50) NULL,
	[StartDate] [datetime] NULL,
	[EndDate] [datetime] NULL,
 CONSTRAINT [PK_Course] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

### Student table script:
CREATE TABLE [dbo].[Student](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[FirstName] [nvarchar](50) NULL,
	[LastName] [nvarchar](50) NULL,
 CONSTRAINT [PK_Student] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

### RegisteredCourse table script:
CREATE TABLE [dbo].[RegisteredCourse](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[StudentId] [int] NOT NULL,
	[CourseId] [int] NOT NULL,
 CONSTRAINT [PK_RegisteredCourse] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

### GetStudentWithRegisteredCourses stored procedure script:
`-- =============================================`
`-- Author:		HajiMirzaei`
`-- Create date: 2020-03-06`
`-- Description:	Get student and registered courses`
`-- =============================================`
`CREATE PROCEDURE [dbo].[GetStudentWithRegisteredCourses]`
	`@StudentId	INT `
`AS`
`BEGIN`
	`SET NOCOUNT ON;`

	`SELECT * FROM dbo.Student WHERE Id = @StudentId`

	`SELECT * FROM dbo.RegisteredCourse WHERE StudentId = @StudentId`
`END`