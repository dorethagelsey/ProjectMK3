# TODO Progress: API Authentication & Protected Routes

## Completed ✅
- [x] Create AuthController with register, login, logout (Sanctum)
- [x] Update routes/api.php: public register/login + protected logout/categories/products

## Next Steps
1. Run `php artisan migrate` (if categories/products tables not created)
2. Test auth flow in Postman:
   - POST /api/register {name, email, password}
   - POST /api/login {email, password} → copy access_token
   - Authorization: Bearer {token} → test GET/POST /api/categories, /api/products
3. Seed data if needed: `php artisan db:seed`
4. Add more features (e.g., user profile, etc.)

Project ready for authenticated API testing!

