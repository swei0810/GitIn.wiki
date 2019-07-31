{
  entities: {

    users: {
      1: {
        id: 1,
        firstName: "Si",
        lastName: "Wei",
        email: "swei@colgate.edu", 
        location: "New York, NY",
        educationIds: [20, 21],
        experienceIds: [30,31],
        skillIds: [40, 41, 42] ,
        summary:  "I am currently participating in a 12-week long software development 
                   bootcamp at App Academy to become a full-stack developer. 
                   I am thrilled to be participating in a highly-selective study abroad group 
                   in Geneva, Switzerland, for upcoming Spring. I will be taking classes at 
                   The Graduate Institute (IHEID) for International studies and French, 
                   while pursing a 14-week part-time internship in an IGO or INGO. 
                   As a Computer Science and International Relations double-major, 
                   I am particularly interested in ways we can use technology for
                   social justice. My professional interests include software development, 
                   cyber security and entrepreneurship. I am actively looking for internships 
                   for Summer 2020 in software engineering.", 
        githubUrl:"https://github.com/swei0810", 
        headLine:, 
        profilePhotoUrl: , 
        coverPhotoUrl:, 
      },
      2: {
        id: 2,
        firstName: "Tara",
        lastName: "Peckham",
        location: "San Francisco, CA",
        email: "tpeckham@gwu.edu", 
        educationIds: 22,
        experienceIds: 32,
        skillIds: 43,
        summary: null, 
        githubUrl: null, 
        headLine: "International Relations Student and George Washington University", 
        profilePhotoUrl: , 
        coverPhotoUrl:, 
      }
    },



    educationItems: {
      20: {
        id: 20,
        userId: 1, 
        school: 'Millbrook School', 
        degree: 'High school', 
        field: null, 
        startYr: 2014, 
        endYr: 2017,
        activities: 'Cum Laude Society, Dorm Leader, Student Tutor, Independent Science Research, Assistant Choreographer',
      },
      21: {
        id: 21,
        userId: 1, 
        school: 'Colgate University', 
        degree: 'B.A.', 
        field: 'Computer Science', 
        startYr: 2017, 
        endYr: 2021,
        activities: 'Varsity Cheerleading, Community Leader, Vice President of Women In Computer Science, Python Tutor',
      },
      22: {
        id: 22,
        userId: 2, 
        school: 'George Washington University', 
        degree: 'B.A.', 
        field: 'International Relations', 
        startYr: 2017, 
        endYr: 2021, 
        activities: 'President of the Student government, Pre-Law society',
      },
    }

    experienceItems: {
      30: {
        id: 11,
        userId: 1,
        title: 'Summer Research Assistant', 
        company: 'Colgate University', 
        location: 'Hamilton, NY', 
        startDate: '06/20/2018', 
        endDate: '08/09/2018', 
        description: 'Collaborate with Dr. Tseng on her research project "Characterization of local natural water and municipal wastewater"',
      },
      31: {
        id: 11,
        userId: 1,
        title: 'Software Engineering Bootcamp', 
        company: 'App Academy', 
        location: 'New York, NY', 
        startDate: '06/10/2019', 
        endDate: null, 
        description: '12-week, full-stack web development bootcamp with < 3% acceptance rate. Covered technologies include: Ruby,Rails, SQL, Javascript, HTML/CSS',
      },
      32: {
        id: 11,
        userId: 2,
        title: 'Legal Intern', 
        company: 'United State Department of Justice', 
        location:'Brookyln, NY', 
        startDate: '06/01/2019', 
        endDate: null, 
        description: 'Student interns are afforded the opportunity to participate in the wide range of work performed by our Assistant United States Attorneys. Intern assignments can include assisting in trial preparation, participating in witness interviews or civil depositions, and legal research and writing. Summer interns are also strongly encouraged to observe hearings and trials in the District Court, and even to participate.',
      },
    }

    skills: {
      40: {
        id: 40,
        userId: 1,
        title: 'Ruby on Rails', 
        endoreserIds: [],
      },
      41: {
        id: 41,
        userId: 1,
        title: 'Java', 
        endoreserIds:[],

      },
      42: {
        id: 42,
        userId: 1,
        title: 'Teamwork', 
        endoreserIds: [], 
      },
      43: {
        id: 43,
        userId: 1,
        title: 'Public Speaking', 
        endoreserIds: [], 
      },
    }

  },

  companies: {
    60: {
      id: 60, 
      profilePhotoUrl: , 
      coverPhotoUrl: , 
    },

    61: {
      id: 61, 
      profilePhotoUrl: , 
      coverPhotoUrl: , 
    },

  }

  errors: {
    login: ["Invalid username or password"],
    forms: ["Title cannot be blank"],
    endorsements: ["Cannot endorse yourself"]
  },
  session: { currentUserId: 1 }
}