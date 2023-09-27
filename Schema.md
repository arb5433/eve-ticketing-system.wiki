* Base Entity
   - Id: number
   - Created: date stamp
   - Updated: date stamp
   - CreatedBy: username
   - UpdatedBy: username

* User
   - Username: string
   - Password: hashed string
   - Type: enum
   - AccessLevelId: number (FK)
   - Description: string
   - Corp: string
   - Alliance: string


* AccessLevel
   - Name: string

* Ticket
   - Description: string
   - Status: enum
   - PricePerUnit: number
   - Quantity: number
   - ConsumerId: number (FK)
   - ProducerId: number (nullable, FK)
   - RequestedTimeframe: string
   - Downpayment: number (nullable)
   - AcceptedByConsumer: boolean
   - AcceptedByProducer: boolean





