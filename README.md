# @bmc/medusa-plugin-restaurant-delivery

A MedusaJS v2 plugin for restaurant and delivery marketplace functionality.

## Features

- **Restaurant Module**: Manage restaurants and restaurant admins
- **Delivery Module**: Track deliveries and drivers
- **Module Links**: Links restaurants to products, deliveries to carts/orders
- **Delivery Workflows**: Complete delivery lifecycle management
- **API Routes**: RESTful endpoints for all operations

## Installation

```bash
npm install @bmc/medusa-plugin-restaurant-delivery
```

## Configuration

Add the plugin to your `medusa-config.ts`:

```typescript
module.exports = defineConfig({
  // ...
  plugins: [
    {
      resolve: "@bmc/medusa-plugin-restaurant-delivery",
      options: {},
    },
  ],
})
```

Run migrations:

```bash
npx medusa db:migrate
```

## Delivery Flow

1. **Customer** creates delivery: `POST /store/deliveries`
2. **Restaurant** accepts: `POST /deliveries/:id/accept`
3. **Driver** claims: `POST /deliveries/:id/claim`
4. **Restaurant** prepares: `POST /deliveries/:id/prepare`
5. **Restaurant** marks ready: `POST /deliveries/:id/ready`
6. **Driver** picks up: `POST /deliveries/:id/pick-up`
7. **Driver** completes: `POST /deliveries/:id/complete`

## API Endpoints

### Restaurants
- `GET /restaurants` - List all restaurants
- `POST /restaurants` - Create a restaurant

### Deliveries
- `POST /store/deliveries` - Create a delivery (customer)
- `POST /deliveries/:id/accept` - Accept delivery (restaurant)
- `POST /deliveries/:id/claim` - Claim delivery (driver)
- `POST /deliveries/:id/prepare` - Start preparing (restaurant)
- `POST /deliveries/:id/ready` - Mark ready for pickup (restaurant)
- `POST /deliveries/:id/pick-up` - Pick up order (driver)
- `POST /deliveries/:id/complete` - Complete delivery (driver)

## Module Links

- `restaurant` ↔ `product` (one-to-many)
- `restaurant` ↔ `delivery` (one-to-many)
- `delivery` ↔ `cart` (one-to-one)
- `delivery` ↔ `order` (one-to-one)

## Development

```bash
# Watch for changes during development
npm run develop

# Build the plugin
npm run build

# Publish locally for testing
npm run publish:local

# Generate database migrations
npm run db:generate
```

## License

MIT
