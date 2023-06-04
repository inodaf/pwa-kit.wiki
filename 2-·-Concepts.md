# Modules

```
src/modules/<module.name>
├── contracts
├── repos
├── usecases
└── views
    ├── components
    ├── hooks
    └── pages
```

The `src/modules` directory serves as the root for all features within the application. It contains subdirectories for different functional modules of the application.


### `src/modules/<module.name>`
A module represents a specific feature or functionality within the application.

### Contracts
This directory contains files that define data transfer objects (DTOs) and describe domain entities related to the the module. It serves as a central place for defining the structure and shape of data exchanged between different parts of the codebase.

- **DTOs:** The `contracts` directory holds request and response DTOs (_Data Transfer Objects_) specific to the feature. These DTOs define the structure and shape of data that is sent and received between the frontend and backend or between different layers of the application. By defining DTOs, the codebase can ensure consistency in data structures and facilitate communication between different components.

- **Domain Entities:** Additionally, the `contracts` directory may contain definitions for domain entities like `User`, `Post`, or other relevant entities related to the a module. These entity definitions establish a common understanding of the data models used throughout the application and help maintain consistency in data representation and manipulation.

By organizing DTOs and domain entity definitions in the contracts directory, the codebase promotes a clear and centralized approach to describing data structures, facilitating data communication and ensuring consistency across different parts of the application.

### Repositories
Contains the repository files related to the module. Repositories are responsible for interacting with external data sources, such as APIs or databases, to fetch or persist data specific to the feature.

```ts
// @ modules/profile/repos/preferences.ts
import { meAPI as api } from "@/modules/profile/apis/me";
import type { Preferences } from "@/modules/profile/contracts/Preferences";

export class PreferencesRepository {
  constructor(
    private readonly cache: Cache,
    private readonly meAPI: MeAPI = api,
    private readonly logger: Logger = sentry,
  ) {}

  async get(): AsyncMaybe<Preferences> {
    if (this.cache.has("preferences")) return this.cache.get("preferences");
    const [preferences, error] = await this.meAPI.get("/preferences").json();

    if (preferences) {
      this.cache.set("preferences", preferences);
      return preferences;
    }

    this.logger.error('get_preferences', error)
    return null
  }
}
```

### Views
The views directory contains the presentation layer files for the hello feature. It further organizes its contents into `components`, `hooks` and `pages` subdirectories.