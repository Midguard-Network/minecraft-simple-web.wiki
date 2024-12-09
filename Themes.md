# How to Add and Configure a Theme in Mc Simple Website

This guide will walk you through the steps to create a new theme for your Mc Simple Website project and integrate it seamlessly into your configuration.

---

## Adding a New Theme

1. **Locate the Theme File**:
   - Navigate to the `themes.ts` file located in the following path: `/assets/config/themes/themes.ts`.

2. **Understand the Theme Structure**:
   - Themes are defined as objects in the `themes` array. Each theme follows this structure:
     ```typescript
     { name: string, primaryColor: string, secondaryColor: string, textColor: string }
     ```

3. **Create Your Theme**:
   - Add a new object to the `themes` array representing your custom theme. For example:
     ```typescript
     { name: "MyCustomTheme", primaryColor: "#123456", secondaryColor: "#654321", textColor: "#abcdef" }
     ```

4. **Save the File**:
   - Save your changes to `themes.ts`.

---

## Configuring the Default Theme

1. **Locate the Configuration File**:
   - Open the main configuration file located at `/assets/config/config.ts`.

2. **Set the Default Theme**:
   - In the `theme` section of the configuration object, set the `defaultTheme` property to the name of your custom theme. For example:
     ```typescript
     theme: {
       defaultTheme: "MyCustomTheme",
       defaultFontFamily: "Poppins"
     }
     ```

3. **Save the File**:
   - Save your changes to `config.ts`.

---

## Testing Your Theme

1. **Verify the Changes**:
   - Open your browser and navigate to the website to ensure your custom theme is applied correctly.

2. **Verify the Changes**:
   - Open your browser and navigate to the local development server. Ensure your custom theme is applied correctly.

---

## Tips for Theme Creation

- **Color Scheme**:
  - Choose colors that complement each other for a visually appealing theme.

- **Testing Across Devices**:
  - Test your theme on different screen sizes to ensure consistent appearance.

- **Naming**:
  - Use descriptive names for your themes to make them easily identifiable.