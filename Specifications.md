## Problem Statement
Identify trends in energy demand from a versatile database for TCNJ campus buildings regarding energy costs, building square footage, energy usage types, building types, building age, and occupancy for TCNJ campus buildings. There needs to be a more efficient way to view this data and draw conclusions from patterns in the database.

## Objective of the Module
* What is the energy consumption of campus buildings on a Gross Square Footage basis?
* What is the carbon equivalent emissions of campus buildings on a Gross Square
Footage basis, on both a site and source basis?
* What are the best indicators of cost of energy demand based on the available
indicators such as energy costs, square footage, usage types, building types,
building age, and occupancy for TCNJ campus buildings?
* What patterns or trends exist in the stated indicators that relate to the associated cost with energy demand?

## Description of Desired End Product
A database back-end and web-based UI/website that has multiple types of users.
1. Admins should be able to modify/add/delete data from the database and manage the list of users.
2. Ordinary users should be able to request data and identify patterns and trends in a visual format.

- Use Case 1. Determine the energy consumption of a campus building on a Gross Square Footage basis.
- Use Case 2. Determine the approximate cost of energy for a campus building in a chosen month.
![](https://github.com/TCNJ-degoodj/cab-project-02-6/blob/main/doc/2b/use_case_2.png)
- Use Case 3. Determine the approximate cost of energy for a campus building given a chosen energy source.
![](https://github.com/TCNJ-degoodj/cab-project-02-6/blob/main/doc/2b/use_case_3.png)

## Importance and Need for the Module
The database should be able to have users query it and pull information from it. This format should make it easier for the stakeholders to understand the relationships between the factors impacting energy demand.

## Research Plan
We will use the provided spreadsheets to obtain the necessary data for the database that we will be constructing. For any further research into energy demand, we will either reach out to Paul Romano (our stakeholder) or use the internet to bridge any gaps in our information. Variables used: Square footage, building age, building type, cost per month (to be chosen by the user), meter ID, meter name, energy source (carbon or electricity).

## Other Existing Systems
The only other system that allows users to view this data would be the provided spreadsheets. This is a highly inefficient way to access the data, since it requires manually looking through thousands of lines of information and no easy way to identify trends/patterns.

## Possible Other Applications
The format of this database could be applied/refactored to many other areas where the same data is available, allowing others to draw their own conclusions about trends in energy demand in their area. Such areas might be other universities or corporate campuses to help identify the economic and environmental factors of energy demand. It could also be used as an aid in things like real estate investment to help get an idea of the costs associated with the buildings being purchased.

## Performance
We won’t have to worry about this aspect of the project, since the data samples will be relatively small, so PostgreSQL won’t have any performance issues retrieving or doing any other operations on the data.

## Security
GitHub should be able to provide some limited security to our code, since there is developer privacy. We’re also using a VM which will have authentication/authorization. Once the project leaves GitHub’s protection and is delivered to TCNJ facilities, we will have a login system and users with the admin status to change user permissions or delete unnecessary accounts.

## Backup and Recovery
In regard to version control, GitHub will allow us to backup previous versions of the code and make branches so in the event that we lose some portion of our code, we can always fall back upon older versions and recover them. Our group should plan to save their code to the repository often (and in separate branches) so it is organized and up to date, also preventing possible merge conflicts. Once the project leaves GitHub’s protection and is delivered to TCNJ facilities, we hope to have a backed-up version of the application, possibly on the cloud/Oracle cloud/web-application portal. We could also potentially implement a decentralized/peer-to-peer connection so in case one server goes down, the application won’t be deleted/lost.

## Technologies and Database Concepts to Learn
We will have a number of database concepts to learn for the completion of this project, such as PostgreSQL and how to write SQL schemas, which can be learned through reading the textbook and taking notes in class. We will also practice making ER diagrams and learn how to use querying in SQL, implementing certain operations such as delete, update/modify, and making transactions. We can also use the internet to learn how to make a proper UI for our database.

## Diagrammatic Representation of System Boundary
![](https://github.com/TCNJ-degoodj/cab-project-02-6/blob/main/doc/2a/system_boundary_diagram.png)

## Quad Chart
![](https://github.com/TCNJ-degoodj/cab-project-02-6/blob/main/doc/2a/quad_chart.png)
