# Database and Schemas
In this project I use Prisma ORM & PostgreSQL because of convinience. It was first-time when I used it so there just simple information. 

In common, I used method of soft deleting and saving dates of creating/changing.

# Models
There you can find information about schemas in my `schema.prisma`. 

## User
User object have only neccessary information because it is not a main part of project. Only name, username, password and optional surname:
```prisma
model User {
  id Int @id @default(autoincrement()) 
  username String @unique
  name String
  surname String
  password String
  createdAt DateTime @default(now())
  deletedAt DateTime?
  passwordChangedAt DateTime
  refreshToken String?
  companies Company[]
}
```

## Comapny
There, DB have common information about it: ownerId, name, URL of yandex maps and status of parsing(status while parsing yandex maps to get points). It has 4 status: 
* IDLE(Not started)
* PROCESSING(Worker working)
* SUCCESS(If saved in DB points)
* FAILED(Something wrong)

```prisma
enum ParsingStatus {
  IDLE        
  PROCESSING  
  SUCCESS     
  FAILED      
}

model Company {
  id Int @id @default(autoincrement()) 
  ownerId Int
  user User @relation(fields: [ownerId], references: [id])
  name String
  yandexMapsUrl String
  createdAt DateTime @default(now())
  deletedAt DateTime?
  statusParsingMaps ParsingStatus @default(IDLE)
  points CompanyPoint[]
}
```

## Company Point
There one of the big schemas: companyId, yandexId(from site), name, adress(to recognize different points), lastParseAt(it helps to remove reviews which appeared before this data) and status of parsing reviews(The same with stauts of parsing points):
```prisma
enum ParsingReviewsStatus {     
  IDLE
  PROCESSING  
  SUCCESS     
  FAILED      
}

model CompanyPoint {
  id Int @id @default(autoincrement()) 
  companyId Int
  company Company @relation(fields: [companyId], references: [id])
  yandexId String @unique
  name String
  address String
  createdAt DateTime @default(now())
  deletedAt DateTime?
  lastParseAt DateTime?
  statusParsingReviews ParsingReviewsStatus @default(IDLE)
  reviews Review[]
}
```

## Review
Only necessary information: pointId, name of reviewer, content(message), rating(from 1 to 5) and aiAnswer. Also there has status of writing answers from AI:
* WAITING (It it does not start)
* SUCCESS (DB got answer)
* FAILED (Something wrong)

```prisma
enum ReviewStatus {
  WAITING  
  SUCCESS     
  FAILED      
}

model Review {
  id Int @id @default(autoincrement()) 
  companyPointId Int
  companyPoint CompanyPoint @relation(fields: [companyPointId], references: [id])
  reviewerName String
  content String
  rating Int
  createdAt DateTime
  aiAnswer String?
  statusWritingAnswer ReviewStatus @default(WAITING)
}
```