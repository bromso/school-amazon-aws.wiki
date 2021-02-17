# Cloud Architecture

Design Principles & Characteristics

## Cloud Architecture Characteristics

### Attributes

- Fault Tolerant
- Scalable
- On-Demand

#### To think of

| Bullet point                                   | Example                                                                                                                                                            |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Avoid Single-point-of-failure**              | Use Amazon own Load Balancer                                                                                                                                       |
| **Apply Horizontal scalability when possible** | Use small nodes/instances that can scale on-demand                                                                                                                 |
| **Create resources on-demand**                 | Use only instances when they are needed                                                                                                                            |
| **Utilize the global presence**                | Amazon has data center all over the world, create the nodes/instances close to were the user are located or gives best advantages from legal or other perspectives |

## Design Principle

| Bullet point               | Description                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------ |
| **Infrastructure as code** | Save every configuration you perform in a Git revision repository.                               |
| **Immutability**           | Try to avoid configuring separate instances. Rather revise the template & create a new instance. |
| **Automation**             | Utilize scripts & templates to support a agile development process                               |

## Perspectives

| Bullet point   | Description                                                                                                                                                 |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Snowflakes** | The nodes/servers works but know one knows why so no one will or can change anything on them because they will brake, like a snowflake                      |
| **Pets**       | Rigorous structure & well maintained nodes/servers. The rigorous structure makes it hard to change one of the nodes                                         |
| **Cattle**     | Don't change the nodes or structure. Never login to a node. Always change the code or templates & create new instances from that & delete the old instances |

## New Challenges

| Bullet point     | Description                                                                                                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Monitoring**   | Monitoring has in traditional IT always been placed in the Infrastructure layer. But in Cloud Architecture, because of the faulty tolerance built into cloud architecture design, monitoring needs to move into the application layer                        |
| **Work methods** | Work methods in the IT departments needs to change & be more in line with what System/Web Development teams has been using for years. A recommendation is to see what the DevOps movement are doing. Decision Processes needs to change in a fully automated |
| **Security**     | In traditional IT, the firewall is set like a a Big Wall around the company resources but if you're on the inside, most resources are unguarded. In Cloud Architecture, every single resource needs to be secure                                             |
