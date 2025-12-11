# 1. Final Artifacts
## 1.1 Final Abstract
[Abstract](https://github.com/JaylenBradley/Aegis-Realty/wiki/Abstract)

## 1.2 Final Poster
[Poster](https://github.com/JaylenBradley/Aegis-Realty/wiki/Poster)

## 1.3 Final Lightning Talk
[Lightning Talk](https://github.com/JaylenBradley/Aegis-Realty/wiki/Lightning-Talk)

## 1.4 Project Management
[Project Kanban Board](https://github.com/orgs/CSC4790-Fall2025-Org/projects/11)

## 1.5 Final Demo Video

# 2. Requirements
## 2.1 Key User Stories

<h2 style="line-height: normal; font-size: 16px; font-weight: 600; margin: 16px 0px 8px; font-family: -apple-system, &quot;system-ui&quot;, sans-serif; color: rgb(204, 204, 204); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(31, 31, 31); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2.1 Key User Stories</h2>
User Story | Status
-- | --
As an investor, I want to search properties by address as I type, so I can quickly find targets. | Completed
As a user, I want to view a polished property details page, so I can assess a listing efficiently. | Completed
As a user, I want to favorite properties, so I can track and revisit them easily. | Completed
As a user, I want a login‑first flow, so access is secured before saving favorites. | Completed
As an analyst, I want an AI‑driven investment analysis with overrides, so I can tailor assumptions. | Completed
As a user, I want the analysis report downloadable as PDF, so I can share it externally. | Completed
As an investor, I want dark/light mode‑friendly analysis UI, so it’s readable in any theme. | Completed
As a user, I want a dedicated Favorites page, so I can browse my saved properties. | Deferred
As an analyst, I want export options (CSV), so I can model scenarios offline. | Deferred
As an investor, I want financing/sensitivity modeling, so I can compare outcomes. | Deferred

<p style="margin: 0px 0px 16px; color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(31, 31, 31); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Shallow trench (MVP) items:</p><ul style="padding-inline-start: 24px; margin-bottom: 0px; color: rgb(204, 204, 204); font-family: -apple-system, &quot;system-ui&quot;, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(31, 31, 31); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Search autocomplete</li><li>Polished property details page</li><li>Favorites (heart toggle)</li><li>Login‑first access</li><li>Analysis with overrides</li><li>PDF report download</li><li>Dark/light mode‑friendly analysis UI</li></ul>


## 2.2 Requirements Analysis Artifact

# 3. Scope Adjustments
We initially had two parts to our project, property analysis and property management. While we were on track to complete and implement both features, we felt that it was better to focus our efforts on just the property analysis feature (our shallow trench). This slight shift in our scope allowed us to produce a better project without feeling overly stressed or burnt out

# 4. Risks

# 5. Design
## 5.1 Design Narrative

Our original design included both property analysis and a full property management system, but as development progressed we narrowed the scope to focus on the analysis features we could complete well. The updated design diagram reflects this shift by showing a streamlined flow where users search for a property, the system validates the address, gathers data from the RentCast API, and then generates market comparisons, trend predictions, and investment insights. The management tools that appeared in the first design now appear only as future extensions. This final design is simpler, more realistic, and better aligned with the core functionality we were able to build this semester.

## 5.2 Design Diagram

[Aegis Realty.pdf](https://github.com/user-attachments/files/24092878/Aegis.Realty.pdf)


# 6. Implementation
## 6.1 Development Environment
[Tech Stack](https://github.com/JaylenBradley/Aegis-Realty/wiki/Tech-Stack)

## 6.2 Implementation Challenges
The hardest part of this project was obtaining the data for the properties. Many APIs were either paid or extremely limited in the data that they allowed us to access. To resolve this, we found the RentCast API that allowed us to access thousands of properties from all across the country. The only caveat was that some properties were missing data (like bedrooms, bathrooms, etc) but at a minimum all had addresses which was enough for our MVP. The second hardest part was loading all of the properties into our database and accessing their attributes. We solved this by creating a script to extract the data from RentCast, transforming it to match our database structure, and then finally loading it into our database

## 6.3 Code Samples
```python
    def fetch_random_properties(self, count: int = 100) -> list:
        all_properties = []

        batch_size = min(500, count)
        remaining = count

        while remaining > 0:
            current_batch = min(batch_size, remaining)
            print(f"🔍 Fetching {current_batch} properties from RentCast API...")

            url = f"{self.BASE_URL}/properties/random"
            headers = {"X-Api-Key": self.api_key}
            params = {"limit": current_batch}

            try:
                response = requests.get(url, headers=headers, params=params, timeout=30)

                print(f"Response status: {response.status_code}")
                print(f"Response headers: {dict(response.headers)}")

                if response.status_code == 401:
                    print("Authentication failed. Check your API key.")
                    print(f"Using API key: {self.api_key[:8]}...{self.api_key[-4:]}")
                    return []

                response.raise_for_status()

                data = response.json()

                if isinstance(data, list):
                    properties = data
                elif isinstance(data, dict) and 'properties' in data:
                    properties = data['properties']
                else:
                    properties = [data] if data else []

                print(f"Received {len(properties)} properties")
                all_properties.extend(properties)
                remaining -= len(properties)

                if len(properties) < current_batch:
                    print(f"Received fewer properties than requested, stopping")
                    break

            except requests.exceptions.RequestException as e:
                print(f"Error fetching random properties: {str(e)}")
                if hasattr(e, 'response') and e.response is not None:
                    print(f"Response content: {e.response.text}")
                break

        return all_properties
```

```python
   def create_property_from_api_data(self, prop_data: dict, db: Session) -> Optional[Property]:
        try:
            last_sale_date = None
            if prop_data.get("lastSaleDate"):
                try:
                    # Parse ISO date string to Python date
                    date_str = prop_data["lastSaleDate"]
                    if date_str.endswith('Z'):
                        date_str = date_str[:-1]
                    dt = datetime.fromisoformat(date_str.split('T')[0])
                    last_sale_date = dt.date()
                except Exception as e:
                    print(f"Date parsing error: {e}")

            property_dict = {
                "formatted_address": prop_data.get("formattedAddress"),
                "address_line1": prop_data.get("addressLine1"),
                "address_line2": prop_data.get("addressLine2"),
                "city": prop_data.get("city"),
                "state": prop_data.get("state"),
                "state_fips": prop_data.get("stateFips"),
                "zip_code": prop_data.get("zipCode"),
                "county": prop_data.get("county"),
                "county_fips": prop_data.get("countyFips"),
                "latitude": prop_data.get("latitude"),
                "longitude": prop_data.get("longitude"),
                "property_type": prop_data.get("propertyType"),
                "bedrooms": prop_data.get("bedrooms"),
                "bathrooms": prop_data.get("bathrooms"),
                "square_footage": prop_data.get("squareFootage"),
                "lot_size": prop_data.get("lotSize"),
                "year_built": prop_data.get("yearBuilt"),
                "assessor_id": prop_data.get("assessorID"),
                "legal_description": prop_data.get("legalDescription"),
                "subdivision": prop_data.get("subdivision"),
                "zoning": prop_data.get("zoning"),
                "last_sale_date": last_sale_date,
                "last_sale_price": prop_data.get("lastSalePrice"),
                "owner_occupied": prop_data.get("ownerOccupied"),
                "features": prop_data.get("features"),
                "hoa": prop_data.get("hoa"),
                "owners": prop_data.get("owner"),
                "tax_assessments": prop_data.get("taxAssessments"),
                "property_taxes": prop_data.get("propertyTaxes"),
                "sale_history": prop_data.get("history")
            }

            property_dict = {k: v for k, v in property_dict.items() if v is not None}

            return Property(**property_dict)

        except Exception as e:
            print(f"Error creating property: {str(e)}")
            print(f"Property data: {json.dumps(prop_data, indent=2, default=str)}")
            return None
```

```python
    def load_properties_to_database(self, properties: list) -> int:
        if not properties:
            print("No properties to load")
            return 0

        print(f"Loading {len(properties)} properties to database...")

        loaded_count = 0

        db = next(get_db())

        try:
            for prop_data in properties:
                formatted_address = prop_data.get("formattedAddress")
                if formatted_address:
                    existing = db.query(Property).filter(
                        Property.formatted_address == formatted_address
                    ).first()

                    if existing:
                        print(f"Property already exists: {formatted_address}")
                        continue

                property_obj = self.create_property_from_api_data(prop_data, db)

                if property_obj:
                    try:
                        db.add(property_obj)
                        db.commit()
                        loaded_count += 1
                        print(f"Loaded property {loaded_count}: {formatted_address}")

                    except Exception as e:
                        print(f"Database error for {formatted_address}: {str(e)}")
                        db.rollback()
                        continue
                else:
                    print(f"Failed to create property object")

        except Exception as e:
            print(f"Critical error during loading: {str(e)}")
            db.rollback()
        finally:
            db.close()

        print(f"Successfully loaded {loaded_count} properties!")
        return loaded_count

    def run(self, mode: str = "random", count: int = 100):
        print("Starting RentCast property loader...")
        print(f"Mode: {mode}, Count: {count}")

        if mode == "random":
            properties = self.fetch_random_properties(count)

            if properties:
                print(f"Fetched {len(properties)} properties from API")
                loaded = self.load_properties_to_database(properties)
                print(f"Final result: {loaded} properties loaded successfully")
            else:
                print("No properties fetched from API")
        else:
            print(f"Unknown mode: {mode}")
```

## 6.4 User Interface
<img width="1668" height="993" alt="Screenshot 2025-12-04 at 1 52 00 PM" src="https://github.com/user-attachments/assets/7b68dc3b-96fb-4464-a439-4f18baf57c8b" />

<img width="1669" height="995" alt="Screenshot 2025-12-04 at 1 58 09 PM" src="https://github.com/user-attachments/assets/70f338c1-e72e-4c59-bd5f-80a21232e09a" />

<img width="1669" height="992" alt="Screenshot 2025-12-04 at 1 55 33 PM" src="https://github.com/user-attachments/assets/61c15c6a-cdd0-4662-a691-31ee4b0c0236" />

# 7. Testing
## 7.1 Test Scenarios
[Test Scenarios](https://github.com/JaylenBradley/Aegis-Realty/wiki/Test-Scenarios)

## 7.2 Alpha Test Results
[Alpha Testing](https://github.com/JaylenBradley/Aegis-Realty/wiki/Alpha-Testing)

## 7.3 Known Issues

# 8. Future Plans
We want to implement two new features:
* Document Analysis: AI-powered lease, insection, and legal document summaries with red-flag detection
* Property Management Tools: Tenant tracking, rent payments, maintenance, and scheduling

We also want to make general UI improvements to make our application more fluid
* Making the search functionality on the home page take you directly to the properties' analysis
* Adding an analyze button on the detailed property page 

# 9. Project Retrospective
## 9.1 Reflection
* What went well: We finished our shallow trench and achieved the core functionality we envisioned for our project
* What could be improved for a future project: Better time allocation to certain features and prioritization of certain tasks
* What "lessons learned" will you carry forward with you from this experience: Take the time to thoroughly hash out and plan your ideas before you code. Coding is about 20% of the work while the other 80% all about planning. Anyone can code and make a project, but not everyone can make one *well*. It's important to delegate tasks and trust your teammates to do their part

## 9.2 Curriculum
What topics were most useful for your senior project:
* Platform Based Computing (frontend development)
* Principles of Database Systems (database management)
* Software Engineering (Agile development & project planning)

Are there any additional topics you recommend for inclusion in the course:
* Learning how to build and connect to an API (backend development)

## 9.3 Advice
Think of a project you will **enjoy** working on. People can get lost in trying to create a startup-level project and something that complex/involved may not be enjoyable. It's important to have good, well thought out projects, but it's also important to have fun working on it. Try to balance both and take the time to learn what your code does rather than solely relying on AI to make your project for you