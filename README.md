# Node-js-project-folder-power-shell-script

powershell -Command @'
# Root folder
mkdir ecommerce-pro;
cd ecommerce-pro;
npm init -y;

# Install packages
npm install express mongoose dotenv cors bcryptjs jsonwebtoken morgan multer nodemailer joi cookie-parser uuid winston express-rate-limit helmet compression swagger-ui-express yamljs;

npm install -D nodemon

# Create folders
mkdir src,src/config,src/loaders,src/api,src/api/controllers,src/api/routes,src/api/validators,src/api/middlewares,src/api/services,src/api/repositories,src/api/models,src/api/events,src/api/helpers,src/core,src/core/errors,src/core/logging,src/core/utils,src/database,src/database/seeders,src/database/factories,src/types,src/constants,src/permissions,src/modules,src/modules/cart,src/modules/payment,src/modules/shipping,src/modules/notifications,src/swagger,public,public/uploads,logs,temp;

# MAIN files
New-Item src/index.js -ItemType File -Value '';
New-Item src/config/app.js -ItemType File -Value '';
New-Item src/config/env.js -ItemType File -Value '';
New-Item src/config/express.js -ItemType File -Value '';

# Loaders
New-Item src/loaders/server.js -ItemType File -Value '';
New-Item src/loaders/mongoose.js -ItemType File -Value '';
New-Item src/loaders/routes.js -ItemType File -Value '';

# API Controllers
New-Item src/api/controllers/auth.controller.js -ItemType File -Value '';
New-Item src/api/controllers/product.controller.js -ItemType File -Value '';
New-Item src/api/controllers/category.controller.js -ItemType File -Value '';
New-Item src/api/controllers/cart.controller.js -ItemType File -Value '';
New-Item src/api/controllers/order.controller.js -ItemType File -Value '';

# API Routes
New-Item src/api/routes/auth.routes.js -ItemType File -Value '';
New-Item src/api/routes/product.routes.js -ItemType File -Value '';
New-Item src/api/routes/category.routes.js -ItemType File -Value '';
New-Item src/api/routes/cart.routes.js -ItemType File -Value '';
New-Item src/api/routes/order.routes.js -ItemType File -Value '';

# API Validators
New-Item src/api/validators/auth.validator.js -ItemType File -Value '';
New-Item src/api/validators/product.validator.js -ItemType File -Value '';
New-Item src/api/validators/category.validator.js -ItemType File -Value '';
New-Item src/api/validators/cart.validator.js -ItemType File -Value '';
New-Item src/api/validators/order.validator.js -ItemType File -Value '';

# API Middlewares
New-Item src/api/middlewares/auth.js -ItemType File -Value '';
New-Item src/api/middlewares/admin.js -ItemType File -Value '';
New-Item src/api/middlewares/errorHandler.js -ItemType File -Value '';
New-Item src/api/middlewares/validator.js -ItemType File -Value '';

# API Services
New-Item src/api/services/auth.service.js -ItemType File -Value '';
New-Item src/api/services/product.service.js -ItemType File -Value '';
New-Item src/api/services/category.service.js -ItemType File -Value '';
New-Item src/api/services/cart.service.js -ItemType File -Value '';
New-Item src/api/services/order.service.js -ItemType File -Value '';

# API Repositories
New-Item src/api/repositories/user.repo.js -ItemType File -Value '';
New-Item src/api/repositories/product.repo.js -ItemType File -Value '';
New-Item src/api/repositories/category.repo.js -ItemType File -Value '';
New-Item src/api/repositories/cart.repo.js -ItemType File -Value '';
New-Item src/api/repositories/order.repo.js -ItemType File -Value '';

# API Models
New-Item src/api/models/user.model.js -ItemType File -Value '';
New-Item src/api/models/product.model.js -ItemType File -Value '';
New-Item src/api/models/category.model.js -ItemType File -Value '';
New-Item src/api/models/cart.model.js -ItemType File -Value '';
New-Item src/api/models/order.model.js -ItemType File -Value '';

# Events
New-Item src/api/events/order.event.js -ItemType File -Value '';
New-Item src/api/events/user.event.js -ItemType File -Value '';
New-Item src/api/events/product.event.js -ItemType File -Value '';

# Helpers
New-Item src/api/helpers/email.helper.js -ItemType File -Value '';
New-Item src/api/helpers/price.helper.js -ItemType File -Value '';
New-Item src/api/helpers/inventory.helper.js -ItemType File -Value '';

# Core
New-Item src/core/errors/api.error.js -ItemType File -Value '';
New-Item src/core/errors/http.error.js -ItemType File -Value '';
New-Item src/core/logging/logger.js -ItemType File -Value '';
New-Item src/core/logging/request.logger.js -ItemType File -Value '';
New-Item src/core/utils/appError.js -ItemType File -Value '';
New-Item src/core/utils/asyncHandler.js -ItemType File -Value '';

# Database
New-Item src/database/seeders/user.seeder.js -ItemType File -Value '';
New-Item src/database/seeders/product.seeder.js -ItemType File -Value '';
New-Item src/database/factories/user.factory.js -ItemType File -Value '';
New-Item src/database/factories/product.factory.js -ItemType File -Value '';

# Types & Constants
New-Item src/types/global.d.ts -ItemType File -Value '';
New-Item src/constants/events.js -ItemType File -Value '';
New-Item src/constants/roles.js -ItemType File -Value '';
New-Item src/constants/status.js -ItemType File -Value '';

# Permissions
New-Item src/permissions/product.permissions.js -ItemType File -Value '';
New-Item src/permissions/user.permissions.js -ItemType File -Value '';

# Modules
New-Item src/modules/cart/cart.module.js -ItemType File -Value '';
New-Item src/modules/payment/payment.module.js -ItemType File -Value '';
New-Item src/modules/shipping/shipping.module.js -ItemType File -Value '';
New-Item src/modules/notifications/notification.module.js -ItemType File -Value '';

# Public
New-Item public/uploads/.gitkeep -ItemType File;

# Logs & temp
New-Item logs/.gitkeep -ItemType File;
New-Item temp/.gitkeep -ItemType File;

# Env file
New-Item .env -ItemType File -Value 'PORT=5000`nMONGO_URI=mongodb://localhost:27017/ecommerce_pro`nJWT_SECRET=secretkey';
'@
