# Rails OAuth Demo - Step-by-Step Build Guide

This guide provides incremental prompts to recreate the Rails OAuth demo app with Auth0 and PKCE. Each step includes testing instructions to verify progress before proceeding.

## Prerequisites
- Ruby 3.1+ installed
- Rails 7.2+ installed  
- Auth0 account (free tier works)
- Terminal access

---

## Step 1: Create Basic Rails Application

**Prompt:**
```
Create a new Rails application in the current directory (/path/to/rails-oauth-demo) with a home page and a protected page. Include:
- HomeController with index action
- ProtectedController with index action (placeholder authentication)
- Routes for root path and /protected
- Basic styling for a professional look
- Views with welcome message and navigation
```

**Test After Step 1:**
```bash
# Start server
rails server

# Visit http://localhost:3000 - should see home page
# Visit http://localhost:3000/protected - should see protected page (no auth yet)
# Both pages should have basic styling and navigation
```

---

## Step 2: Add OAuth Dependencies

**Prompt:**
```
Add OAuth gems to the Gemfile for Auth0 integration:
- omniauth
- omniauth-auth0  
- omniauth-rails_csrf_protection
- dotenv-rails for environment variables

Run bundle install and create .env files for configuration.
```

**Test After Step 2:**
```bash
# Verify gems installed
bundle list | grep omniauth

# Check .env files exist
ls -la .env*

# .env.example should have placeholder Auth0 config
cat .env.example
```

---

## Step 3: Configure Auth0 Integration

**Prompt:**
```
Configure Auth0 OAuth with Authorization Code Flow and PKCE:
- Create config/initializers/omniauth.rb with Auth0 provider
- Use environment variables for client ID, domain, and callback URL
- Set callback path to /auth/auth0/callback
- Include openid email profile scopes
- Add detailed comments explaining PKCE security benefits
```

**Test After Step 3:**
```bash
# Check omniauth config exists
cat config/initializers/omniauth.rb

# Verify environment variables are referenced
grep -i auth0 config/initializers/omniauth.rb

# Restart server to load new initializer
rails server
```

---

## Step 4: Create Authentication Controller

**Prompt:**
```
Create AuthController to handle OAuth flow:
- login action that redirects to /auth/auth0
- callback action that processes OAuth response and stores user data in session
- logout action that clears session and redirects to Auth0 logout
- failure action for error handling
- Include comprehensive error handling and logging
```

**Test After Step 4:**
```bash
# Check auth controller exists
cat app/controllers/auth_controller.rb

# Verify routes include auth paths
rails routes | grep auth

# Test login redirect (should fail until Auth0 configured)
curl -I http://localhost:3000/login
```

---

## Step 5: Add Authentication Helpers

**Prompt:**
```
Update ApplicationController with authentication helpers:
- user_signed_in? method to check authentication status
- current_user method to access user data
- authenticate_user! method to protect routes
- session_valid? method with 24-hour expiration
- Make helpers available to views
```

**Test After Step 5:**
```bash
# Check application controller has helpers
grep -A 10 "user_signed_in?" app/controllers/application_controller.rb

# Verify helper_method declaration
grep "helper_method" app/controllers/application_controller.rb
```

---

## Step 6: Secure Protected Routes

**Prompt:**
```
Update ProtectedController to require authentication:
- Add before_action :authenticate_user!
- Remove any placeholder authentication code
- Ensure unauthenticated users are redirected to login
```

**Test After Step 6:**
```bash
# Check protected controller is secure
cat app/controllers/protected_controller.rb

# Test protection (should redirect to login)
curl -I http://localhost:3000/protected
# Should return 302 redirect
```

---

## Step 7: Update Views with Authentication

**Prompt:**
```
Update views to support authentication:
- Home page: conditional login/logout buttons based on user state
- Protected page: display basic user information from ID token
- Show user name, email, verification status, and login time
- Add proper error handling for time formatting
- Include profile pictures if available
```

**Test After Step 7:**
```bash
# Check views have conditional content
grep -A 5 "user_signed_in?" app/views/home/index.html.erb

# Verify protected page shows user info
grep "current_user" app/views/protected/index.html.erb
```

---

## Step 8: Configure Auth Routes

**Prompt:**
```
Add authentication routes to config/routes.rb:
- login, logout paths
- /auth/:provider/callback for OAuth callback
- /auth/failure for error handling
- Ensure routes are properly named for path helpers
```

**Test After Step 8:**
```bash
# Verify auth routes exist
rails routes | grep -E "(login|logout|callback|failure)"

# Check route helpers work
rails console -e "puts Rails.application.routes.url_helpers.login_path"
```

---

## Step 9: Add Professional Styling

**Prompt:**
```
Enhance application.css with professional styling:
- Clean, modern design with cards and shadows
- Responsive button styles
- Profile picture styling (round avatars)
- User information display formatting
- Color-coded sections for better UX
```

**Test After Step 9:**
```bash
# Check CSS has been enhanced
wc -l app/assets/stylesheets/application.css
# Should be significantly longer than default

# Start server and verify styling
rails server
# Visit localhost:3000 - should look professional
```

---

## Step 10: Create .gitignore File

**Prompt:**
```
Create a comprehensive .gitignore file for this Rails project including:
- Environment variables (.env files)
- Rails temporary files
- Log files
- Storage uploads
- Auth0 configuration
- Editor files
- OS generated files
```

**Test After Step 10:**
```bash
# Verify .gitignore exists and is comprehensive
cat .gitignore | grep -E "(\.env|log|tmp|auth0)"

# Check it catches important files
git status --ignored | head -20
```

---

## Step 11: Configure Auth0 Application

**Setup Instructions (Manual):**
1. Go to [manage.auth0.com](https://manage.auth0.com)
2. Create new "Regular Web Application"
3. Configure Application URIs:
   - **Allowed Callback URLs:** `http://localhost:3000/auth/auth0/callback`
   - **Allowed Logout URLs:** `http://localhost:3000`
   - **Allowed Web Origins:** `http://localhost:3000`
4. Copy Domain, Client ID, and Client Secret
5. Update `.env` file with real values

**Test After Step 11:**
```bash
# Update .env with real Auth0 values
cat .env

# Test login flow
rails server
# Visit localhost:3000, click "Login with Auth0"
# Should redirect to Auth0 and back successfully
```

---

## Step 12: Add Comprehensive Documentation

**Prompt:**
```
Create comprehensive README documentation explaining:
- What PKCE is and why it's important for public clients
- Step-by-step Auth0 setup instructions
- Security features implemented
- How the OAuth flow works
- Installation and usage instructions
- References to OAuth specifications
```

**Test After Step 12:**
```bash
# Check README is comprehensive
wc -l README.md
# Should be 150+ lines

# Verify PKCE explanation exists
grep -A 10 -B 5 "PKCE" README.md
```

---

## Final Integration Test

**Complete Flow Test:**
```bash
# 1. Start fresh session
rails server

# 2. Visit home page (unauthenticated)
# Should see "Login with Auth0" button

# 3. Click login
# Should redirect to Auth0

# 4. Complete Auth0 authentication
# Should redirect back to protected page

# 5. Verify user info displayed
# Should show name, email, verification status

# 6. Test logout
# Should clear session and return to home

# 7. Test direct protected access
# Should redirect to login when not authenticated
```

---

## Common Issues & Solutions

**Callback URL Mismatch:**
- Ensure Auth0 callback URL exactly matches: `http://localhost:3000/auth/auth0/callback`

**500 Errors on Time Formatting:**
- Check views have `rescue` blocks for time parsing
- Ensure `authenticated_at` is stored as ISO8601 string

**CSRF Token Issues:**
- Verify `omniauth-rails_csrf_protection` gem is installed
- Check `OmniAuth.config.allowed_request_methods` includes `:get`

**Missing Redirects:**
- Confirm routes include all auth paths
- Verify `redirect_after_login` session handling

---

## Success Criteria

✅ **Authentication Flow:**
- Login redirects to Auth0
- Successful callback stores user data
- Protected routes require authentication
- Logout clears session properly

✅ **Security Features:**
- PKCE automatically implemented
- Session validation with expiration
- No tokens stored in browser
- Secure logout with Auth0

✅ **User Experience:**
- Professional styling
- Clear user information display
- Intuitive navigation
- Error handling for edge cases

✅ **Code Quality:**
- Comprehensive documentation
- Explanatory comments about PKCE
- Proper error handling
- Clean, readable code structure