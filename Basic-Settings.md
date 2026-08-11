# Welcome!
This wiki includes essential setup instructions for deployment, presented through various explanations to facilitate easy implementation.

### Setup Steps
1. Installing Fastlane
2. Creating a Match Repository
3. Registering Certificates in the Match Repository
4. Creating or Adding an SSH Private Key for GitHub
5. Creating and Registering a Google Service Account
6. Creating and Registering an API Key on the App Store
7. Obtaining the Apple Developer Team ID for the App Owner
8. Writing a Simple GitHub Actions YML
9. Adding Keys and Values to GitHub Secrets

### 1. Installing Fastlane
If you are using macOS, the easiest way is to install it globally via Homebrew without using Bundler. For Windows, please refer to the official documentation at [Fastlane Docs](https://docs.fastlane.tools/) for detailed installation instructions.

> Most macOS systems come with Ruby pre-installed, so you do not need to install it separately.

#### Using Homebrew
```bash
brew install fastlane
```

#### Using RubyGems
```bash
sudo gem install fastlane
```

### 2. Creating a Match Repository
After installing Fastlane, create a private repository on GitHub wherever you prefer. If you're unsure what to name the repository, simply add 'Certs' to the end of your existing project repository name.

> [!WARNING]
> Note that since this repository manages App Store certificates, it must always remain private. It is recommended to add a clear description and set strict access permissions.

[Move to create a new private repository](https://github.com/new)

#### Example
<img width="800" alt="example" src="https://github.com/user-attachments/assets/23b78bd5-11cd-4c59-9e6d-de7aa6b4fbb6" />

### 3. Registering Certificates in the Match Repository
Now, you need to register the deployment certificates (e.g., Provisioning Profile) in the newly created private repository. This is also very simple. Open a terminal and navigate to the root folder of your Flutter project, or skip this step and directly enter the terminal commands below. Then, follow the Fastlane instructions displayed in the terminal in real time.

> [!WARNING]
> Entering the correct bundle identifier is the most important step. At times, you may need to log in to Apple—make sure to use an account that has permission to deploy the Flutter project. Even if two-factor authentication occurs, there’s no need to worry, as you typically only need to register for deployment once unless there’s a special case requiring replacement. Using the app owner’s account is the safest and best option.

```bash
fastlane match appstore
```

### 4. Creating or Adding an SSH Private Key for GitHub
This step covers general GitHub SSH keys. For more detailed information, please refer to [GitHub Docs](https://docs.github.com/ko/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

If Git is installed, the Git Bash program is usually installed by default. Open the Git Bash program and replace the email in the terminal commands below with your own before executing them.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

After completing the additional steps following the command input, the SSH key file will be generated. Open the file and copy its contents. Then, go to [GitHub Settings SSH New](https://github.com/settings/ssh/new) to register the new SSH key.

> [!WARNING]
> Do not lose the contents of the newly created SSH key. Keep it safe.

#### Example
<img width="800" alt="example" src="https://github.com/user-attachments/assets/41e6db2d-7e6a-4fc0-a7d4-095fda5ca1e3" />

### 5. Creating and Registering a Google Service Account
Now, create a Play Store service account (IAM account) through the Google Cloud Console, and grant the appropriate permissions to this account for your Play Store, then invite it. First, go to [Google Cloud Console](https://console.cloud.google.com/)
 and create a project. If you already have one, you can skip this step.

#### Step 1
Click the button highlighted in red, then click the `New Project` button. If you are part of a company, there may already be a Google Cloud Console project. If one exists, click on it to select it.

<img width="800" alt="step 1" src="https://github.com/user-attachments/assets/de7e5cc5-44d8-44c2-9676-0427083736cb" />

#### Step 2
Once you have created or selected a project, click on the search bar and type `IAM`. In the search results, you will see the `Service Accounts` entry. Click on it to proceed.

<img width="800" alt="step 2" src="https://github.com/user-attachments/assets/05946a03-a755-41f4-9e87-9657bf809b7c" />

#### Step 3
After navigating to the page, click the `Create Service Account` button. You can enter any account information you like. Then, skip the separate permission settings and click `Done` to complete the process.

<img width="800" alt="step 3-1" src="https://github.com/user-attachments/assets/5ecd3add-815e-474d-ae43-827340376c46" />
<img width="568" alt="step 3-2" src="https://github.com/user-attachments/assets/85ee1c0f-bedb-43a7-adfc-03a7f672f79f" />

#### Step 4
Click on the newly created IAM account and go to the `Keys` section. Then, follow the image below to create a JSON key file and download it to your local machine.

<img width="800" alt="step 4-1" src="https://github.com/user-attachments/assets/fb6a8bcc-60d4-4148-b437-d107dce0491a" />
<img width="800" alt="step 4-2" src="https://github.com/user-attachments/assets/57e8a5bd-5588-4403-b2ce-a776da1f660f" />
<img width="800" alt="step 4-3" src="https://github.com/user-attachments/assets/a106ef15-cbcf-4286-8165-6fdeb493d2ff" />
<br/><br/>

Now, add the downloaded JSON file to the android/app/ folder of your Flutter project and name it `service-account.json`. If your project is in a public repository, ensure that this file is added separately during the deployment process.

#### Using GitHub Secrets
Another method is to encode the contents of the JSON file in Base64 and add it as a key in GitHub Secrets. Then, pass the value in the following format:

```yml
- name: Deploy Android and iOS
  uses: MTtankkeo/flutter-fastlane-action@v1.0
  with:
     # Must be provided in Base64 format
     service-account-json: ${{ secrets.SERVICE_ACCOUNT_JSON_BASE64 }}
```

#### Google Play Android Developer API
Now go to [Google Play Android Developer API](https://console.cloud.google.com/marketplace/product/google/androidpublisher.googleapis.com) and enable the Google Play Android Developer API so that Fastlane can remotely upload your project to the Play Store.

#### Play Store Console - Invite User
And... Now you need to invite the Google service account (IAM account) to the Google Play Console using the app owner account. For permissions, select all items under the `Releases` category.

<img width="800" alt="invite_user-1" src="https://github.com/user-attachments/assets/a32f9d95-2c40-4e93-9fae-8f1821f6aa10" />
<img width="800" alt="invite_user-2" src="https://github.com/user-attachments/assets/0a004a87-46d0-4b80-8e27-534d82f8596a" />

### 6. Creating and Registering an API Key on the App Store
Move to [App Store Connect API](https://appstoreconnect.apple.com/access/integrations/api). The logged-in account must be the app owner or an account with equivalent permissions.

#### Step 1
According to the image below, click the `+` button, enter the project name, and set the role to `Admin`.

<img width="800" alt="step 1-1" src="https://github.com/user-attachments/assets/5a45dedf-90fc-47fb-a7ae-d70c22f1ff6d" />
<img width="800" alt="step 1-2" src="https://github.com/user-attachments/assets/b2db2b78-7d22-4452-a2f3-166e3a08640e" />

#### Step 2
Next, click the `Download` button to download the .p8 file for the newly created active key.

> [!WARNING]
> Be careful not to lose the downloaded `.p8` file.

<img width="800" alt="step 2-1" src="https://github.com/user-attachments/assets/32826289-0028-491e-84c6-632b3dd6fb32" />

#### GitHub Actions Input Relationships
<img width="800" alt="step 2-2" src="https://github.com/user-attachments/assets/a3cc1007-7e57-443c-9f43-b67412282fd7" />

### 7. Obtaining the Apple Developer Team ID for the App Owner
After going to [Apple Developer](https://developer.apple.com/account), scroll down to find `Membership Details`. Then, copy the value of the `Team ID` and save it in a note or secure location.

#### GitHub Actions Input Relationships
<img width="800" alt="example" src="https://github.com/user-attachments/assets/1e9eb662-0e66-4d47-a264-348a83ae2031" />

### 8. Writing a Simple GitHub Actions YML
Move to [templates/basic_deploy.yml](https://github.com/MTtankkeo/flutter-fastlane-action/blob/main/templates/basic_deploy.yml) or [templates/advanced_depoy.yml](https://github.com/MTtankkeo/flutter-fastlane-action/blob/main/templates/advanced_depoy.yml) to download a basic GitHub Actions template YML, add it to the `.github/workflows/` folder in your Flutter project, and then commit and push the changes.

> See Also, In the template, either remove the comments or add additional settings to ensure that the Flutter app can build successfully.

### 9. Adding Keys and Values to GitHub Secrets
The GitHub Secrets that must be defined are as follows:

- APP_STORE_CONNECT_ISSUER_ID
- APP_STORE_CONNECT_KEY_ID
- APP_STORE_CONNECT_KEY
- APP_STORE_TEAM_ID
- MATCH_PASSWORD `Match password that you set`
- SSH_PRIVATE_KEY `GitHub SSH key that you set`

#### Example
<img width="800" alt="example" src="https://github.com/user-attachments/assets/3f78fc83-c482-401e-9166-69136b88c425" />

### Good job!
All the preparation steps are now complete! The provided basic template uses workflow_dispatch, so go to the Actions tab in your Flutter project's GitHub repository, select the `Deploy` workflow, and click the `Run workflow` button. You can then enter the build version and build number to attempt the deployment.

Thank you.
