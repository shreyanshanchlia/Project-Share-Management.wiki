# Contracts
1. **Project**
   - Stores project information
      * Project Name
      * Project ID
      * Founders [ ]
1. **Contributor**
   - Stores Contributor Details
      * Contributor ID
      * Contributor Account Address
      * Contributor Name
      * Contributor Designation
      * Contributor Profile Picture [link]
1. **Ownership**
   - Store Shares for each contributor
      * [`Mapping` Project ID => `Mapping` [Contributor ID => Balance]]
1. 