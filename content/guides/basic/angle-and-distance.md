---
title: "Angle & distance"
authors: ["Vorn"]
date: 2026-09-06
---

# Vectors and Motion

## Vectors

Usually when we talk about locations in space we describe them using *vectors*: a collection of numbers describing distance along various axes.  Right now we're working in two dimensions, so a vector has two components:

```lua
-- I'm going to name the components, but it's also common to just use an array
-- table.  There are a lot of vector math libraries out there (which for the
-- purposes of teaching I'm pretending you don't use) and a lot of the better
-- ones let you use either letters or numbers to refer to specific components.
local vecIndex = {}
local vecMeta = {__index = vecIndex}

local function Vec(x, y) 
  return setmetatable({x = x, y = y}, vecMeta)
end

local exampleVector = Vec(1,5) -- now exampleVector is a table `{x = 1, y = 5}`
-- and it has whatever methods I put into the metatable. Those are next!
```

Vectors are mathematical objects, and we can do arithmetic on them!  We can add and subtract vectors:

```lua
-- these make it so `v + w` and `v - w` work, where v and w are Vecs
function vecMeta:__add(other)
  return Vec(self.x + other.x, self.y + other.y)
end

function vecMeta:__sub(other)
  return Vec(self.x - other.x, self.y - other.y)
end
```

{% love 600,600 %}
SCALING = 50
RANGE = 3
PROXIMITY = 0.5

BLUE = {143/255, 169/255, 255/255}
YELLOW = {205/255, 170/255, 66/255}
GREEN = {2/255, 116/255, 101/255}
DARK_GREEN = {1/255, 40/255, 34/255}
LIGHT_GREY = {214/255, 214/255, 214/255}
DARK_GREY = {135/255, 135/255, 135/255}

local vecIndex = {}
local vecMeta = {__index = vecIndex}

function Vec(x, y)
  return setmetatable({x = x, y = y}, vecMeta)
end

function vecMeta:__add(other)
  return Vec(self.x + other.x, self.y + other.y)
end

function vecMeta:__sub(other)
  return Vec(self.x - other.x, self.y - other.y)
end

function vecMeta:__unm()
  return Vec(-self.x, -self.y)
end

function vecIndex:length()
  return math.sqrt(self.x^2 + self.y^2)
end

local a = Vec(1, 2)
local b = Vec(-2, 2.5)

local function drawVec(color, vec, name, calculated)
  love.graphics.setLineWidth(5 / SCALING)
  love.graphics.setColor(color)
  love.graphics.line(0, 0, vec.x, vec.y)
  local circle_rad = 5
  if calculated then circle_rad = 2.5 end
  love.graphics.circle('fill', vec.x, vec.y, circle_rad / SCALING)
  love.graphics.circle('fill', 0, 0, 2.5 / SCALING)
  local pos_x, pos_y = love.graphics.transformPoint(vec.x, vec.y)
  if vec.y < 0 then pos_y = pos_y - 16 end
  love.graphics.push()
  love.graphics.origin()
  love.graphics.print(string.format('%s: %0.1f, %0.1f', name, vec.x, vec.y), pos_x, pos_y)
  love.graphics.pop()
end

function love.draw()
  love.graphics.scale(SCALING)
  love.graphics.translate(RANGE * 2, RANGE * 2)
  -- outlands fill
  love.graphics.setColor(DARK_GREEN)
  love.graphics.rectangle('fill', -RANGE * 2, -RANGE * 2, RANGE, RANGE * 4)
  love.graphics.rectangle('fill', -RANGE * 2, -RANGE * 2, RANGE * 4, RANGE)
  love.graphics.rectangle('fill', RANGE, -RANGE * 2, RANGE, RANGE * 4)
  love.graphics.rectangle('fill', -RANGE * 2, RANGE, RANGE * 4, RANGE)
  -- gridlines
  love.graphics.setLineWidth(1 / SCALING)
  love.graphics.setColor(GREEN)
  for i = -(RANGE * 2 - 1), RANGE * 2 - 1 do
    love.graphics.line(-RANGE * 2, i, RANGE * 2, i)
    love.graphics.line(i, -RANGE * 2, i, RANGE * 2)
  end
  -- axes
  love.graphics.setLineWidth(2 / SCALING)
  love.graphics.line(-RANGE * 2, 0, RANGE * 2, 0)
  love.graphics.line(0, -RANGE * 2, 0, RANGE * 2)
  -- vectors
  local plus = a + b
  local minus = a - b
  drawVec(BLUE, a, 'a')
  drawVec(YELLOW, b, 'b')
  drawVec(LIGHT_GREY, plus, 'a + b', true)
  drawVec(DARK_GREY, minus, 'a - b', true)
  local offset = 1 / SCALING
  -- coordinate legs
  love.graphics.setLineWidth(2 / SCALING)
  love.graphics.setColor(BLUE)
  love.graphics.line(0, a.y, a.x, a.y)
  love.graphics.line(a.x, 0, a.x, a.y)
  love.graphics.line(0, plus.y + offset, a.x, plus.y + offset)
  love.graphics.line(plus.x + offset, 0, plus.x + offset, a.y)
  love.graphics.line(0, minus.y + offset, a.x, minus.y + offset)
  love.graphics.line(minus.x + offset, 0, minus.x + offset, a.y)
  love.graphics.setColor(YELLOW)
  love.graphics.line(0, b.y, b.x, b.y)
  love.graphics.line(b.x, 0, b.x, b.y)
  love.graphics.line(a.x, plus.y - offset, plus.x, plus.y - offset)
  love.graphics.line(plus.x - offset, a.y, plus.x - offset, plus.y)
  love.graphics.line(a.x, minus.y - offset, minus.x, minus.y - offset)
  love.graphics.line(minus.x - offset, a.y, minus.x - offset, minus.y)
end

local target

function love.mousepressed(x, y)
  local pos = Vec(love.graphics.inverseTransformPoint(x,y))
  if (a - pos):length() < PROXIMITY then
    target = a
  elseif (b - pos):length() < PROXIMITY then
    target = b
  end
end

function love.mousereleased()
  target = nil
end

function love.update(dt)
  if target then
    local x, y = love.graphics.inverseTransformPoint(love.mouse.getPosition())
    local squareSize = math.max(math.abs(x), math.abs(y))
    if squareSize > RANGE then
      local resize = RANGE / squareSize
      x, y = x * resize, y * resize
    end
    target.x, target.y = x, y
  end
end
{% endlove %}

and multiply and divide a vector by a number:

```lua
-- similarly, `v * x`, `v / x`, and `-v`, where v is a Vec and x is a number
function vecMeta:__mul(other)
  return Vec(self.x * other, self.y * other)
end

function vecMeta:__div(other)
  return Vec(self.x / other, self.y / other)
end

function vecMeta:__unm()
  return Vec(-self.x, -self.y)
end
```

A vector also has a *length* or *magnitude*, which is just the result of applying the Pythagorean theorem:

```lua
function vecIndex:length()
  return math.sqrt(self.x^2 + self.y^2)
end
```

It's really common to need a vector that is in the same direction as another but has a magnitude of 1, so there's a method for doing that, *normalization*:

```lua
function vecIndex:normalize()
  return self / self:length()
end
```

{% love 600,600 %}
BLUE = {143/255, 169/255, 255/255}
YELLOW = {205/255, 170/255, 66/255}
GREEN = {2/255, 116/255, 101/255}
DARK_GREEN = {1/255, 40/255, 34/255}
LIGHT_GREY = {214/255, 214/255, 214/255}
DARK_GREY = {135/255, 135/255, 135/255}

local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end

SCALING = 50
LEFT = -3
RIGHT = 3
TOP = -2
BOTTOM = 3
PROXIMITY = 0.5
DIAL_SCALING = 125
DIAL_OFFSET = Vec(300,550)
GRID_CUTOFF_Y = 500

local boundary_vectors = {
  Vec(LEFT, 0),
  Vec(RIGHT, 0),
  Vec(0, TOP),
  Vec(0, BOTTOM)
}

local gridTransform = love.math.newTransform()
gridTransform:scale(SCALING)
gridTransform:translate(-2 * LEFT, -2 * TOP)

local dialTransform = love.math.newTransform()
dialTransform:scale(DIAL_SCALING)
local scaledOffset = DIAL_OFFSET / DIAL_SCALING
dialTransform:translate(scaledOffset.x, scaledOffset.y)

local a = Vec(2, -1)
local scale = 1.5

local justifyOpposites = {
  left = 'right',
  center = 'center',
  right = 'left'
}

local justifyOffsets = {
  left = 0,
  center = 50,
  right = 100
}

local function annotateLine(text, first, second, justify, istop)
  local lineOffset = second - first
  local angle = lineOffset:angle()
  local trueJustify = justify
  if lineOffset.x < 0 then
    angle = angle - math.pi
    trueJustify = justifyOpposites[justify]
  end
  local anchor
  if justify == 'left' then
    anchor = first
  elseif justify == 'right' then
    anchor = second
  else
    anchor = (first + second) / 2
  end
  local yOffset = -2
  if istop then yOffset = 18 end
  anchor = Vec(love.graphics.transformPoint(anchor.x, anchor.y))
  love.graphics.push()
  love.graphics.origin()
  love.graphics.printf(text, anchor.x, anchor.y, 100, trueJustify, angle, 1, 1, justifyOffsets[trueJustify], yOffset)
  love.graphics.pop()
end

local function drawVec(color, vec, name, calculated)
  love.graphics.setLineWidth(5 / SCALING)
  love.graphics.setColor(color)
  love.graphics.line(0, 0, vec.x, vec.y)
  local circleRad = 5
  if calculated then circleRad = 2.5 end
  love.graphics.circle('fill', vec.x, vec.y, circleRad / SCALING)
  love.graphics.circle('fill', 0, 0, 2.5 / SCALING)
  annotateLine(string.format('||%s|| = %0.1f', name, vec:length()), Vec(0,0), vec, 'right', calculated)
  local posX, posY = love.graphics.transformPoint(vec.x, vec.y)
  love.graphics.push()
  love.graphics.origin()
  local posXOffset, posYOffset, posJustify
  if calculated then
    posYOffset = 18
  else
    posYOffset = -2
  end
  if vec.x > 0 then
    posXOffset = 0
    posJustify = 'left'
  else
    posXOffset = 100
    posJustify = 'right'
  end
  love.graphics.printf(string.format('%s: %0.1f, %0.1f', name, vec.x, vec.y), posX, posY, 100, posJustify, nil, nil, nil, posXOffset, posYOffset)
  love.graphics.pop()
end


function love.draw()
  love.graphics.push()
  love.graphics.applyTransform(gridTransform)
  -- outlands fill
  love.graphics.setColor(DARK_GREEN)
  local gridHeight = (BOTTOM - TOP) * 2
  local gridWidth = (RIGHT - LEFT) * 2
  love.graphics.rectangle('fill', LEFT, TOP * 2, LEFT, gridHeight)
  love.graphics.rectangle('fill', RIGHT, TOP * 2, RIGHT, gridHeight)
  love.graphics.rectangle('fill', LEFT * 2, TOP, gridWidth, TOP)
  love.graphics.rectangle('fill', LEFT * 2, BOTTOM, gridWidth, BOTTOM)
  -- gridlines
  love.graphics.setLineWidth(1 / SCALING)
  love.graphics.setColor(GREEN)
  for i = LEFT * 2, RIGHT * 2 do
    love.graphics.line(i, BOTTOM * 2, i, TOP * 2)
  end
  for i = TOP * 2, BOTTOM * 2 do
    love.graphics.line(LEFT * 2, i, RIGHT * 2, i)
  end
  -- axes
  love.graphics.setLineWidth(2 / SCALING)
  love.graphics.line(LEFT * 2, 0, RIGHT * 2, 0)
  love.graphics.line(0, TOP * 2, 0, BOTTOM * 2)
  local b = a * scale
  if scale > 1 then
    drawVec(YELLOW, b, 'a*s', true)
    drawVec(BLUE, a, 'a')
  else
    drawVec(BLUE, a, 'a')
    drawVec(YELLOW, b, 'a*s', true)
  end
  local offset = 1 / SCALING
  -- coordinate legs
  love.graphics.setLineWidth(2 / SCALING)
  love.graphics.pop()
  love.graphics.push()
  love.graphics.setColor(GREEN)
  love.graphics.applyTransform(dialTransform)
  love.graphics.setLineWidth(1 / DIAL_SCALING)
  for i = -8, 8 do
    local x = i/4
    local hatchLength = 0.05
    if x % 1 == 0 then hatchLength = 0.1 end
    love.graphics.line(x, -hatchLength, x, hatchLength)
  end
  love.graphics.line(-2,0,2,0)
  love.graphics.setColor(BLUE)
  love.graphics.circle('fill', 1, 0, 0.025)
  love.graphics.setColor(YELLOW)
  love.graphics.circle('fill', scale, 0, 0.05)
  love.graphics.pop()
end

local activeControl

local function scaleControl(dt)
  scale, _ = dialTransform:inverseTransformPoint(love.mouse.getPosition())
  if scale < -2 then
    scale = -2
  elseif scale > 2 then
    scale = 2
  end
end

local function vectorControl(dt)
  local p = Vec(gridTransform:inverseTransformPoint(love.mouse.getPosition()))
  local lengths = {1}
  for _,boundary in ipairs(boundary_vectors) do
    table.insert(lengths, dotProduct(boundary, boundary) / dotProduct(p, boundary))
  end
  table.sort(lengths)
  while lengths[1] < 0 do
    table.remove(lengths, 1)
  end
  a = p * lengths[1]
end

function love.mousepressed(x, y)
  if y > GRID_CUTOFF_Y then
    -- set up for scale wiggling
    activeControl = scaleControl
  else
  local pos = Vec(gridTransform:inverseTransformPoint(x,y))
  if (a - pos):length() < PROXIMITY then
    activeControl = vectorControl
  end
  end
end

function love.mousereleased()
  activeControl = nil
end

function love.update(dt)
  if activeControl then activeControl(dt) end
end
{% endlove %}

LÖVE does not know what vectors actually are: whenever it needs something like a vector, it will actually ask for the components individually.  For instance, if you want to draw a line from `a` to `b`, use `love.graphics.line(a.x, a.y, b.x, b.y)`.  As expected, when you use vectors this way, the coordinates are usually in pixels.

This mini library works for now, but a proper vector library will have many more abilities and probably work better too.  Check out the list at awesome-love2d!

## Velocity and Acceleration

Velocity can also be described using vectors!  Velocity is expressed in the same distance units as position vectors (by default, pixels), per second, so that after one second, an entity with constant velocity `v` will move `v` pixels.

Applying velocity is really simple: in the `love.update` function, or some function eventually called by `love.update`:

`position = position + velocity * dt`

Acceleration is a vector too!  this is usually in px/s^2.  To apply acceleration, this is the simplest accurate way:

```lua
position = position + velocity * dt + acceleration * dt * dt / 2
velocity = velocity + acceleration * dt
```

With this thing, we can make games like Asteroids!

```lua
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end

local function randomAngle() return (love.math.random() - 0.5) * 2 * math.pi end

local function pointCircleCollide(point, circleCenter, circleRadius)
  -- since we don't actually care what the distance is,
  -- I just reduced it to the boolean
  return (circleCenter - point):length() < circleRadius
end

WINDOW_SIZE = 600 -- how big is the window? (px)

STARTING_POSITION = Vec(300,300) -- where does the ship start? (px)
STARTING_ANGLE = math.pi / 4 -- which direction does the ship start pointed in? (rad)

SHIP_ACCELERATION = 100 -- how quickly does the ship accelerate? (px/s^2)
SHIP_ROTATION = math.pi -- how quickly does the ship turn? (rad/s)

BULLET_SPEED = 400 -- how fast does a bullet move? (px/s)
BULLET_LIFE = 1.25 -- how long does a bullet last? (s)
BULLET_COOLDOWN = 0.25 -- how long does it take for the gun to recharge? (s)

SHIP_POLYGON = {20, 0, -15, 10, -10, 0, -15, -10} -- what shape is the ship? (px)
GUN_OFFSET = 20 -- how far in front of the center of the ship is the gun? (px)
BULLET_RADIUS = 2 -- how big do we draw bullets? (px)

-- data for the various sizes of asteroid:
-- radius: the radius of an asteroid (px)
-- speed: the speed of an asteroid (px/s)
-- score: how many points destroying an asteroid of this size gets you (points)
-- nextSize: the size used the asteroids that appear after this one is destroyed (an index into this table)
-- asteroids all start at size 1 on level start

ASTEROID_SIZES = {
  {radius = 50, speed = 25, score = 1, nextSize = 2},
  {radius = 25, speed = 50, score = 2, nextSize = 3},
  {radius = 12, speed = 100, score = 4},
}

local score, level, ship, asteroids, bullets

-- wrap a vector around, so it is always within the window
local function wrap(v)
  return Vec(v.x % WINDOW_SIZE, v.y % WINDOW_SIZE)
end

-- I want acceleration to be optional:
-- most things in this game don't accelerate; only the ship does.
-- also, the 'universe' is only the size of the window, so it wraps

-- move: update an entity's location and velocity
-- entity: the entity to update. it must contain pos and vel, the entity's position and velocity
-- dt: the amount of time elapsed
-- acceleration: the amount of acceleration to apply. if not present, then no acceleration happens.
local function move(entity, dt, acceleration)
  entity.pos = entity.pos + entity.vel * dt
  if acceleration then
    -- i just add the acceleration term only when it actually exists
    entity.pos = entity.pos + acceleration * dt^2 / 2
    entity.vel = entity.vel + acceleration * dt
  end
  entity.pos = wrap(entity.pos)
end

-- destroy the asteroid at index; this might spawn more, smaller asteroids
local function killAsteroid(index)
  local asteroid = asteroids[index]
  if asteroid.size.nextSize then
    for i = 1, 2 do
      local size = ASTEROID_SIZES[asteroid.size.nextSize]
      local direction = angleVector(randomAngle())
      local pos = asteroid.pos + direction * size.radius
      local vel = direction * size.speed
      local newAsteroid = {pos = pos, vel = vel, size = size}
      table.insert(asteroids, newAsteroid)
    end
  end
  score = score + asteroid.size.score
  -- swap the last asteroid into this one's slot
  asteroids[index] = asteroids[#asteroids]
  asteroids[#asteroids] = nil
end

-- start a new level
local function levelUp()
  -- clear out any bullets and asteroids (not that there should be any of the latter)
  bullets = {}
  asteroids = {}
  ship.heat = 0
  level = level + 1
  local count = level + 2
  -- pick a direction to start the new pile of asteroids
  local angleOffset = randomAngle()
  local angleInterval = math.pi * 2 / count
  for i = 1, count do
    local size = ASTEROID_SIZES[1]
    -- space asteroids evenly around the ship's current position
    local pos = ship.pos + angleVector(i * angleInterval + angleOffset) * 200
    -- and make them go in a bunch of different directions
    local vel = angleVector(randomAngle()) * size.speed
    local asteroid = {pos = pos, vel = vel, size = size}
    table.insert(asteroids, asteroid)
  end
end

-- start a new game
local function reset()
  score = 0
  level = 0
  ship = {
    pos = STARTING_POSITION,
    vel = Vec(0,0),
    angle = STARTING_ANGLE,
    heat = 0 -- a bullet will only fire if this is at 0.
  }
  levelUp()
end

function love.update(dt)
  if ship then
    -- controls
    if love.keyboard.isScancodeDown("a") or love.keyboard.isScancodeDown("left") then
      ship.angle = ship.angle - SHIP_ROTATION * dt
    end
    if love.keyboard.isScancodeDown("d") or love.keyboard.isScancodeDown("right") then
      ship.angle = ship.angle + SHIP_ROTATION * dt
    end
    local acceleration
    if love.keyboard.isScancodeDown("w") or love.keyboard.isScancodeDown("up") then
      local direction = angleVector(ship.angle)
      acceleration = direction * SHIP_ACCELERATION
    end
    if love.keyboard.isScancodeDown("space") and ship.heat == 0 then
      local direction = angleVector(ship.angle)
      -- the bullet comes out of the front of the ship
      -- and adds the ship's velocity to its own so it doesn't look dumb
      local bullet = {
        pos = ship.pos + direction * GUN_OFFSET,
        vel = ship.vel + direction * BULLET_SPEED,
        life = BULLET_LIFE
      }
      table.insert(bullets, bullet)
      ship.heat = BULLET_COOLDOWN
    end
    move(ship, dt, acceleration)
    ship.heat = math.max(ship.heat - dt, 0)
  end

  -- move the asteroids
  for _, asteroid in ipairs(asteroids) do
    move(asteroid, dt)
  end

  -- move bullets, and also handle other things
  local lastBulletIndex = 1
  for _, bullet in ipairs(bullets) do
    move(bullet, dt)
    local alive = true
    -- does this bullet hit an asteroid?
    for a, asteroid in ipairs(asteroids) do
      if pointCircleCollide(bullet.pos, asteroid.pos, asteroid.size.radius) then
        killAsteroid(a)
        alive = false
        break
      end
    end
    -- make the bullet older
    bullet.life = bullet.life - dt
    alive = alive and bullet.life > 0
    if alive then
      -- move this bullet up next to other bullets that are still alive
      bullets[lastBulletIndex] = bullet
      lastBulletIndex = lastBulletIndex + 1
    end
  end
  -- clear out stale entries
  local l = #bullets
  for k = lastBulletIndex,l do
    bullets[k] = nil
  end

  -- check ship-asteroid collision
  if ship then
    for _, asteroid in ipairs(asteroids) do
      if pointCircleCollide(ship.pos, asteroid.pos, asteroid.size.radius) then
        -- just kill the ship
        ship = nil
        break
      end
    end
  end
  -- and finally, level up if we're out of asteroids
  if #asteroids == 0 then levelUp() end
end

function love.keypressed()
  if not ship then
    reset()
  end
end

function love.draw()
  -- because the world wraps, we're just going to draw a bunch copies
  -- so the stuff that is centered offscreen will appear
  for xOffset = -WINDOW_SIZE, WINDOW_SIZE, WINDOW_SIZE do
    for yOffset = -WINDOW_SIZE, WINDOW_SIZE, WINDOW_SIZE do
      love.graphics.push()
      love.graphics.translate(xOffset, yOffset)
      if ship then
        -- drawing a positioned polygon isn't very easy: l.g.polygon doesn't have transformation arguments
        -- so instead, I apply positioning transformations and then draw the polygon.
        love.graphics.push()
        love.graphics.translate(ship.pos.x, ship.pos.y)
        love.graphics.rotate(ship.angle)
        love.graphics.polygon('line', SHIP_POLYGON)
        love.graphics.pop()
      else
        -- the game-over state is just "there is no ship"
        love.graphics.printf("press a key to play again", 150, 200, 300,'center')
      end
      for _,asteroid in ipairs(asteroids) do
        love.graphics.circle('line', asteroid.pos.x, asteroid.pos.y, asteroid.size.radius)
      end
      for _,bullet in ipairs(bullets) do
        love.graphics.circle('fill', bullet.pos.x, bullet.pos.y, BULLET_RADIUS)
      end
      love.graphics.pop()
    end
  end
  love.graphics.print(score, 0, 0)
end

reset()
```

{% love 600,600 %}
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end

local function randomAngle() return (love.math.random() - 0.5) * 2 * math.pi end

local function pointCircleCollide(point, circleCenter, circleRadius)
  -- since we don't actually care what the distance is,
  -- I just reduced it to the boolean
  return (circleCenter - point):length() < circleRadius
end

WINDOW_SIZE = 600 -- how big is the window? (px)

STARTING_POSITION = Vec(300,300) -- where does the ship start? (px)
STARTING_ANGLE = math.pi / 4 -- which direction does the ship start pointed in? (rad)

SHIP_ACCELERATION = 100 -- how quickly does the ship accelerate? (px/s^2)
SHIP_ROTATION = math.pi -- how quickly does the ship turn? (rad/s)

BULLET_SPEED = 400 -- how fast does a bullet move? (px/s)
BULLET_LIFE = 1.25 -- how long does a bullet last? (s)
BULLET_COOLDOWN = 0.25 -- how long does it take for the gun to recharge? (s)

SHIP_POLYGON = {20, 0, -15, 10, -10, 0, -15, -10} -- what shape is the ship? (px)
GUN_OFFSET = 20 -- how far in front of the center of the ship is the gun? (px)
BULLET_RADIUS = 2 -- how big do we draw bullets? (px)

-- data for the various sizes of asteroid:
-- radius: the radius of an asteroid (px)
-- speed: the speed of an asteroid (px/s)
-- score: how many points destroying an asteroid of this size gets you (points)
-- nextSize: the size used the asteroids that appear after this one is destroyed (an index into this table)
-- asteroids all start at size 1 on level start

ASTEROID_SIZES = {
  {radius = 50, speed = 25, score = 1, nextSize = 2},
  {radius = 25, speed = 50, score = 2, nextSize = 3},
  {radius = 12, speed = 100, score = 4},
}

local score, level, ship, asteroids, bullets

-- wrap a vector around, so it is always within the window
local function wrap(v)
  return Vec(v.x % WINDOW_SIZE, v.y % WINDOW_SIZE)
end

-- I want acceleration to be optional:
-- most things in this game don't accelerate; only the ship does.
-- also, the 'universe' is only the size of the window, so it wraps

-- move: update an entity's location and velocity
-- entity: the entity to update. it must contain pos and vel, the entity's position and velocity
-- dt: the amount of time elapsed
-- acceleration: the amount of acceleration to apply. if not present, then no acceleration happens.
local function move(entity, dt, acceleration)
  entity.pos = entity.pos + entity.vel * dt
  if acceleration then
    -- i just add the acceleration term only when it actually exists
    entity.pos = entity.pos + acceleration * dt^2 / 2
    entity.vel = entity.vel + acceleration * dt
  end
  entity.pos = wrap(entity.pos)
end

-- destroy the asteroid at index; this might spawn more, smaller asteroids
local function killAsteroid(index)
  local asteroid = asteroids[index]
  if asteroid.size.nextSize then
    for i = 1, 2 do
      local size = ASTEROID_SIZES[asteroid.size.nextSize]
      local direction = angleVector(randomAngle())
      local pos = asteroid.pos + direction * size.radius
      local vel = direction * size.speed
      local newAsteroid = {pos = pos, vel = vel, size = size}
      table.insert(asteroids, newAsteroid)
    end
  end
  score = score + asteroid.size.score
  -- swap the last asteroid into this one's slot
  asteroids[index] = asteroids[#asteroids]
  asteroids[#asteroids] = nil
end

-- start a new level
local function levelUp()
  -- clear out any bullets and asteroids (not that there should be any of the latter)
  bullets = {}
  asteroids = {}
  ship.heat = 0
  level = level + 1
  local count = level + 2
  -- pick a direction to start the new pile of asteroids
  local angleOffset = randomAngle()
  local angleInterval = math.pi * 2 / count
  for i = 1, count do
    local size = ASTEROID_SIZES[1]
    -- space asteroids evenly around the ship's current position
    local pos = ship.pos + angleVector(i * angleInterval + angleOffset) * 200
    -- and make them go in a bunch of different directions
    local vel = angleVector(randomAngle()) * size.speed
    local asteroid = {pos = pos, vel = vel, size = size}
    table.insert(asteroids, asteroid)
  end
end

-- start a new game
local function reset()
  score = 0
  level = 0
  ship = {
    pos = STARTING_POSITION,
    vel = Vec(0,0),
    angle = STARTING_ANGLE,
    heat = 0 -- a bullet will only fire if this is at 0.
  }
  levelUp()
end

function love.update(dt)
  if ship then
    -- controls
    if love.keyboard.isScancodeDown("a") or love.keyboard.isScancodeDown("left") then
      ship.angle = ship.angle - SHIP_ROTATION * dt
    end
    if love.keyboard.isScancodeDown("d") or love.keyboard.isScancodeDown("right") then
      ship.angle = ship.angle + SHIP_ROTATION * dt
    end
    local acceleration
    if love.keyboard.isScancodeDown("w") or love.keyboard.isScancodeDown("up") then
      local direction = angleVector(ship.angle)
      acceleration = direction * SHIP_ACCELERATION
    end
    if love.keyboard.isScancodeDown("space") and ship.heat == 0 then
      local direction = angleVector(ship.angle)
      -- the bullet comes out of the front of the ship
      -- and adds the ship's velocity to its own so it doesn't look dumb
      local bullet = {
        pos = ship.pos + direction * GUN_OFFSET,
        vel = ship.vel + direction * BULLET_SPEED,
        life = BULLET_LIFE
      }
      table.insert(bullets, bullet)
      ship.heat = BULLET_COOLDOWN
    end
    move(ship, dt, acceleration)
    ship.heat = math.max(ship.heat - dt, 0)
  end

  -- move the asteroids
  for _, asteroid in ipairs(asteroids) do
    move(asteroid, dt)
  end

  -- move bullets, and also handle other things
  local lastBulletIndex = 1
  for _, bullet in ipairs(bullets) do
    move(bullet, dt)
    local alive = true
    -- does this bullet hit an asteroid?
    for a, asteroid in ipairs(asteroids) do
      if pointCircleCollide(bullet.pos, asteroid.pos, asteroid.size.radius) then
        killAsteroid(a)
        alive = false
        break
      end
    end
    -- make the bullet older
    bullet.life = bullet.life - dt
    alive = alive and bullet.life > 0
    if alive then
      -- move this bullet up next to other bullets that are still alive
      bullets[lastBulletIndex] = bullet
      lastBulletIndex = lastBulletIndex + 1
    end
  end
  -- clear out stale entries
  local l = #bullets
  for k = lastBulletIndex,l do
    bullets[k] = nil
  end

  -- check ship-asteroid collision
  if ship then
    for _, asteroid in ipairs(asteroids) do
      if pointCircleCollide(ship.pos, asteroid.pos, asteroid.size.radius) then
        -- just kill the ship
        ship = nil
        break
      end
    end
  end
  -- and finally, level up if we're out of asteroids
  if #asteroids == 0 then levelUp() end
end

function love.keypressed()
  if not ship then
    reset()
  end
end

function love.draw()
  -- because the world wraps, we're just going to draw a bunch copies
  -- so the stuff that is centered offscreen will appear
  for xOffset = -WINDOW_SIZE, WINDOW_SIZE, WINDOW_SIZE do
    for yOffset = -WINDOW_SIZE, WINDOW_SIZE, WINDOW_SIZE do
      love.graphics.push()
      love.graphics.translate(xOffset, yOffset)
      if ship then
        -- drawing a positioned polygon isn't very easy: l.g.polygon doesn't have transformation arguments
        -- so instead, I apply positioning transformations and then draw the polygon.
        love.graphics.push()
        love.graphics.translate(ship.pos.x, ship.pos.y)
        love.graphics.rotate(ship.angle)
        love.graphics.polygon('line', SHIP_POLYGON)
        love.graphics.pop()
      else
        -- the game-over state is just "there is no ship"
        love.graphics.printf("press a key to play again", 150, 200, 300,'center')
      end
      for _,asteroid in ipairs(asteroids) do
        love.graphics.circle('line', asteroid.pos.x, asteroid.pos.y, asteroid.size.radius)
      end
      for _,bullet in ipairs(bullets) do
        love.graphics.circle('fill', bullet.pos.x, bullet.pos.y, BULLET_RADIUS)
      end
      love.graphics.pop()
    end
  end
  love.graphics.print(score, 0, 0)
end

reset()
{% endlove %}

## Linear interpolation (lerp)

If you don't want to think about velocity, stuff can still move; one way to do this is with linear interpolation: with start and end points and a time variable, just plug 'em in:

```lua
local function lerp(a, b, t)
  return a + (b - a) * t
end
```

# Distance
## Distance between points
All we have to do is subtract the points' vectors and find the length of the resulting vector:

```lua
local function pointPointDistance(source, target)
  return (target - source):length()
end
```

## Distance between circles
Circles are also pretty simple: It's just the distance between the centers, minus the radius of the circle(s).

```lua
-- in addition to the actual distance, this gives a boolean that's true
-- if the point is inside the circle
local function pointCircleDistance(point, circleCenter, circleRadius)
  local distance = pointPointDistance(point, circleCenter)
  return distance - circleRadius, distance < circleRadius
end

-- this one also gives a boolean that's true if the circles overlap
local function circleCircleDistance(firstCenter, firstRadius, secondCenter, secondRadius)
  local distance = pointPointDistance(firstCenter, secondCenter)
  local combinedRadius = firstRadius + secondRadius
  return distance - combinedRadius, distance < combinedRadius
end
```

{% love 600,600 %}
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end

BLUE = {143/255, 169/255, 255/255}
YELLOW = {205/255, 170/255, 66/255}
WHITE = {1,1,1}
GREY = {99/255, 99/255, 99/255}
RED = {1,0,0}
CONTROL_RADIUS = 10
CIRCLE_CONTROL_DISTANCE = 10
MINIMUM_CIRCLE_SIZE = CONTROL_RADIUS + CIRCLE_CONTROL_DISTANCE
MAXIMUM_CIRCLE_SIZE = 300

local entities = {
  {
    pos = Vec(200,300),
    rad = 100,
    isCircle = false,
    color = BLUE
  },
  {
    pos = Vec(500,200),
    rad = 100,
    isCircle = true,
    color = YELLOW
  }
}

local target_entity, target_type

local components = {
  { -- ring
    draw = function(e)
      local entity = entities[e]
      if entity.isCircle then
        love.graphics.setColor(entity.color)
        love.graphics.circle('line', entity.pos.x, entity.pos.y, entity.rad)
      end
    end,
    clickCheck = function(e,v)
      local entity = entities[e]
      return entity.isCircle and math.abs((entity.pos - v):length() - entity.rad) <= CIRCLE_CONTROL_DISTANCE
    end,
    update = function(dt)
      entities[target_entity].rad = (Vec(love.mouse.getPosition()) - entities[target_entity].pos):length()
      if entities[target_entity].rad < MINIMUM_CIRCLE_SIZE then entities[target_entity].rad = MINIMUM_CIRCLE_SIZE end
      if MAXIMUM_CIRCLE_SIZE < entities[target_entity].rad then entities[target_entity].rad = MAXIMUM_CIRCLE_SIZE end
    end,
    release = function(x,y) end
  },
  { -- point
    draw = function(e)
      local entity = entities[e]
      love.graphics.setColor(entity.color)
      love.graphics.circle('fill', entity.pos.x, entity.pos.y, CONTROL_RADIUS)
    end,
    clickCheck = function(e,v)
      local entity = entities[e]
      local d = (entity.pos - v):length()
      return d <= CONTROL_RADIUS
    end,
    update = function(dt)
      entities[target_entity].pos = Vec(love.mouse.getPosition())
    end,
    release = function(x,y) end
  },
  { -- toggle
    draw = function(e)
      local entity = entities[e]
      love.graphics.setColor(entity.color)
      if entity.isCircle then
        love.graphics.rectangle('fill', 1, 600 - 25 * e, 24, 24)
        love.graphics.setColor(0,0,0,1)
        love.graphics.circle('line', 13, 600 - 25 * e + 12, 9.5)
      else
        love.graphics.rectangle('line', 1.5, 600 - 25 * e + 0.5, 23, 23)
        love.graphics.circle('fill', 13, 600 - 25 * e + 12, 2)
      end
    end,
    clickCheck = function(e,v)
      return v.x < 25 and 600 - 25 * e < v.y and v.y < 600 - 25 * e + 25
    end,
    update = function(dt) end,
    release = function(x,y)
      if x < 25 and 600 - 25 * target_entity < y and y < 625 - 25 * target_entity then
        entities[target_entity].isCircle = not entities[target_entity].isCircle
      end
    end
  }
}

function love.draw()
  for _,component in ipairs(components) do
    for e = 1,#entities do
      component.draw(e)
    end
  end
  local full_offset = entities[2].pos - entities[1].pos
  local theta = full_offset:angle()
  if full_offset.x < 0 then theta = theta + math.pi end
  local direction = full_offset:normalize()
  local distance = full_offset:length()
  local line_start, line_end
  if entities[1].isCircle then
    line_start = entities[1].pos + direction * entities[1].rad
    distance = distance - entities[1].rad
  else
    line_start = entities[1].pos
  end
  if entities[2].isCircle then
    line_end = entities[2].pos - direction * entities[2].rad
    distance = distance - entities[2].rad
  else
    line_end = entities[2].pos
  end
  love.graphics.setColor(GREY)
  local big_midpoint = (entities[1].pos + entities[2].pos) / 2 
  love.graphics.printf(string.format('%0.1f', full_offset:length()), big_midpoint.x, big_midpoint.y, 100, 'center', theta, nil, nil, 50, 18)  

  if entities[1].isCircle then
    local midpoint = (entities[1].pos + line_start) / 2
    love.graphics.line(entities[1].pos.x, entities[1].pos.y, line_start.x, line_start.y)
    love.graphics.printf(string.format('%0.1f',entities[1].rad), midpoint.x, midpoint.y, 100, 'center', theta, nil, nil, 50, -2)  
  end
  if entities[2].isCircle then
    local midpoint = (entities[2].pos + line_end) / 2
    love.graphics.line(entities[2].pos.x, entities[2].pos.y, line_end.x, line_end.y)
    love.graphics.printf(string.format('%0.1f',entities[2].rad), midpoint.x, midpoint.y, 100, 'center', theta, nil, nil, 50, -2)  
  end
  love.graphics.line(entities[2].pos.x, entities[2].pos.y, line_start.x, line_start.y)
  if distance < 0 then
    love.graphics.setColor(RED)
  else
    love.graphics.setColor(WHITE)
  end
  love.graphics.line(line_start.x, line_start.y, line_end.x, line_end.y)
  local true_midpoint = (line_start + line_end) / 2
    love.graphics.printf(string.format('%0.1f', distance), true_midpoint.x, true_midpoint.y, 100, 'center', theta, nil, nil, 50, -2)  

end

function love.mousepressed(x, y)
  local location = Vec(x,y)
  for i = #components,1,-1 do
    local component = components[i]
    for e = #entities,1,-1 do
      if component.clickCheck(e, location) then
        target_entity, target_type = e, component
        return
      end
    end
  end
end

function love.mousereleased(x, y)
  if target_type then
    target_type.release(x, y)
  end
  target_entity, target_type = nil, nil
end

function love.update(dt)
  if target_type then
    target_type.update(dt)
  end
end
{% endlove %}

## Manhattan Distance
Sometimes Pythagorean distance is not the thing you really want.  If your character can only move straight horizontally or vertically, then you will want to count distance that way.  This is called *Manhattan* or *Taxicab* distance.  This is just addition of the absolute values of the x and y distances.

```lua
local function manhattan_distance(source, target)
  local offset = target - source
  return math.abs(offset.x) + math.abs(offset.y)
end  
```

## Broadway Distance

Or maybe your character can also move diagonally but only at 45° angles.  In this case, the Broadway distance is best!  You'll need to know how long it takes to move diagonally: If the character actually moves at the same speed in every direction, it takes √2 ≈ 1.4142 times as long to move diagonally as it does to move horizontally, but I have seen games where it takes exactly the same time (chess kings, StarTropics) or 1.5 times (D&D 3rd Edition, Alpha Centauri).

```lua
local function broadway_distance(source, target, relative_diagonal_time)
  local diagonal_penalty = relative_diagonal_time - 1
  local offset = target - source
  local abs_x, abs_y = math.abs(offset.x), math.abs(offset.y)
  return math.min(abs_x, abs_y) * diagonal_penalty + math.max(abs_x, abs_y)
end
```

{% love 600, 600 %}
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end


local function quadinize(filename, cols, rows, cell_width, cell_height)
  local image = love.graphics.newImage(filename)
  local format = image:getFormat()
  local quads = {}
  for y = 0, rows - 1 do
    for x = 0, cols - 1 do
      local i = y*cols + x + 1
      quads[i] = love.graphics.newQuad(x * cell_width, y * cell_height, cell_width, cell_height, image)
    end
  end
  return image, quads
end

GRID_CUTOFF_Y = 500
DIAL_MIN = 1
DIAL_MAX = 2
DIAL_NOTCHES = {math.sqrt(2), 1.5}
NOTCH_THRESHOLD = 1/100

local fdata = 'iVBORw0KGgoAAAANSUhEUgAAADIAAAAyCAMAAAAp4XiDAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAMUExURf///2YeAGZmAAAAAHYbt9AAAAAEdFJOU////wBAKqn0AAAACXBIWXMAAA7CAAAOwgEVKEqAAAAAGXRFWHRTb2Z0d2FyZQBQYWludC5ORVQgNS4xLjEyEwFHdAAAALhlWElmSUkqAAgAAAAFABoBBQABAAAASgAAABsBBQABAAAAUgAAACgBAwABAAAAAgAAADEBAgARAAAAWgAAAGmHBAABAAAAbAAAAAAAAADydgEA6AMAAPJ2AQDoAwAAUGFpbnQuTkVUIDUuMS4xMgAAAwAAkAcABAAAADAyMzABoAMAAQAAAAEAAAAFoAQAAQAAAJYAAAAAAAAAAgABAAIABAAAAFI5OAACAAcABAAAADAxMDAAAAAAg38vHHLQ098AAAC5SURBVEhL7Y3bDsMgDEMZ+/9/XuMLI0WR1lWT9sCpGoxji/a8zN1K2a9T/1ppVae1HMOEx0raazHNiGkcd3zQYQZe4NedZgj50pjHITOg1tKBcCV9OKt5rkRiKB0jbaXlF5UpYSGYHBUuOJhxRdeDd1w/TK+geYyGdDzAkx5nBh6QYehN0/yskoEHZBh60zSfVTLwgAxDb5omVSSCu69coj0qesWuFCiwsisFCqzsSoECK7tSoMCZ3l/T9xHLo9rMSgAAAABJRU5ErkJggg=='
local f = love.data.decode('data', 'base64', fdata)
---@diagnostic disable-next-line: param-type-mismatch
local img = love.graphics.newImage(f)
local quads = {}
for y = 0,1 do
  for x = 0,1 do
    local i = 2*y+x+1
    quads[i] = love.graphics.newQuad(x, y, 1, 1, 2, 2)
  end
end

local kings = {
  Vec(7, 10),
  Vec(18, 14)
}

local diagonal_cost = math.sqrt(2)

local boardTransform = love.math.newTransform(0, 0, 0, 25)
local dialTransform = love.math.newTransform(50, 550, 0, 500 / (DIAL_MAX - DIAL_MIN), 500, DIAL_MIN, 0)

local function clamp(x, lo, hi)
  return math.max(lo,math.min(x, hi))
end

local function sign(x)
  if x == 0 then
    return 0
  else
    return x / math.abs(x)
  end
end

local function manhattan_distance(a, b)
  local d = b - a
  return math.abs(d.x) + math.abs(d.y)
end

local function broadway_distance(a, b, diagonal_cost)
  local d = b - a
  return math.min(d.x, d.y) * diagonal_cost + math.max(d.x, d.y) - math.min(d.x, d.y)
end

local justify_opposites = {
  left = 'right',
  center = 'center',
  right = 'left'
}

local justify_offsets = {
  left = 0,
  center = 50,
  right = 100
}

local function annotate_line(text, first, second, justify, istop)
  local line_offset = second - first
  local angle = line_offset:angle()
  local true_justify = justify
  if line_offset.x < 0 then
    angle = angle - math.pi
    true_justify = justify_opposites[justify]
  end
  local anchor
  if justify == 'left' then
    anchor = first
  elseif justify == 'right' then
    anchor = second
  else
    anchor = (first + second) / 2
  end
  local y_offset = -2
  if istop then y_offset = 18 end
  anchor = Vec(love.graphics.transformPoint(anchor.x, anchor.y))
  love.graphics.push()
  love.graphics.origin()
  love.graphics.printf(text, anchor.x, anchor.y, 100, true_justify, angle, 1, 1, justify_offsets[true_justify], y_offset)
  love.graphics.pop()
end

function love.draw()
  love.graphics.push()
  love.graphics.applyTransform(boardTransform)
  for x = 0,23 do
    for y = 0,19 do
      local parity = (x + y) % 2
      love.graphics.draw(img, quads[3 + parity], x, y)
    end
  end
  for i, position in ipairs(kings) do
    love.graphics.draw(img, quads[i], position.x, position.y)
  end
  -- the lines
  local direct_line = kings[2] - kings[1]
  local diagonal_length = math.min(math.abs(direct_line.x), math.abs(direct_line.y))
  local diagonal = Vec(sign(direct_line.x), sign(direct_line.y)) * diagonal_length
  local diagonal_corner = kings[1] + diagonal
  local manhattan_corner
  if math.abs(direct_line.x) > math.abs(direct_line.y) then
    manhattan_corner = Vec(kings[2].x, kings[1].y)
  else
    manhattan_corner = Vec(kings[1].x, kings[2].y)
  end

  love.graphics.setLineWidth(1/25)
  love.graphics.translate(0.5, 0.5)
  love.graphics.line(kings[1].x, kings[1].y, manhattan_corner.x, manhattan_corner.y)
  love.graphics.line(manhattan_corner.x, manhattan_corner.y, kings[2].x, kings[2].y)
  love.graphics.line(kings[1].x, kings[1].y, diagonal_corner.x, diagonal_corner.y)
  love.graphics.line(diagonal_corner.x, diagonal_corner.y, kings[2].x, kings[2].y)
  annotate_line(string.format('%0.2f',diagonal_length * diagonal_cost), kings[1], diagonal_corner, 'center', true)
  if (diagonal_corner - kings[2]):length() > 0 then
    annotate_line(string.format('%d',(diagonal_corner - kings[2]):length()), diagonal_corner, kings[2], 'center', true)
  end
  annotate_line(string.format('%d',(kings[1] - manhattan_corner):length()), kings[1], manhattan_corner, 'center', false)
  annotate_line(string.format('%d',(manhattan_corner - kings[2]):length()), manhattan_corner, kings[2], 'center', false)
  love.graphics.pop()
  love.graphics.push()
  love.graphics.applyTransform(dialTransform)
  love.graphics.setLineWidth(1/500)
  love.graphics.line(1,0,2,0)
  love.graphics.circle('fill', diagonal_cost, 0, 1/100)
  love.graphics.line(1, 0.01, 1, -0.01)
  love.graphics.line(2, 0.01, 2, -0.01)
  for _,notch in ipairs(DIAL_NOTCHES) do
    love.graphics.line(notch, 0.01, notch, -0.01)
  end
  for i = 11,19 do
    love.graphics.line(i/10, 0.005, i/10, -0.005)
  end
  love.graphics.pop()
end

local active_control, active_king

local function king_control(dt)
  local x, y = love.mouse.getPosition()
  y = math.min(y, GRID_CUTOFF_Y - 1)
  x, y = boardTransform:inverseTransformPoint(x, y)
  local cell = Vec(math.floor(x), math.floor(y))
  kings[active_king] = cell
end

local function cost_control(dt)
  local x, y = love.mouse.getPosition()
  x, y = dialTransform:inverseTransformPoint(x, y)
  x = clamp(x, DIAL_MIN, DIAL_MAX)
  for _, notch in ipairs(DIAL_NOTCHES) do
    if math.abs(x - notch) < NOTCH_THRESHOLD then
      x = notch
    end
  end
  diagonal_cost = x
end

function love.mousepressed(x, y)
  if y < GRID_CUTOFF_Y then
    x, y = boardTransform:inverseTransformPoint(x, y)
    local cell = Vec(math.floor(x), math.floor(y))
    for k, king in ipairs(kings) do
      if cell == king then
        active_control = king_control
        active_king = k
      end
    end
  else
    active_control = cost_control
  end
end

function love.update(dt)
  if active_control then
    active_control(dt)
  end
end

function love.mousereleased(x, y)
  active_control = nil
end
{% endlove %}

# Angle

In LOVE, like most computery things, angles are expressed in *radians*, where 2pi radians is a whole circle.  These angles work *clockwise*: like in most contexts, a rotation of a quarter turn (pi/2 radians) will take the positive x direction to the positive y direction, and in LOVE, +x is right and +y is down.

## Using angles with LOVE

The usual use for an angle is to rotate things!  Many drawable objects have the ability to get rotated themselves.  Here, I'll slowly rotate two images.

```lua
local theta = 0

local img = love.graphics.newImage('assets/whale.png')

local function canonicalAngle(theta)
  return (theta + math.pi) % (2 * math.pi) - math.pi
end

function love.update(dt)
  theta = canonicalAngle(theta + dt)
end

function love.draw()
  love.graphics.draw(img, 100, 100, theta)
  love.graphics.draw(img, 300, 100, theta, 1, 1, img:getWidth()/2, img:getHeight()/2)
  love.graphics.circle('fill', 100, 100, 3)
  love.graphics.circle('fill', 300, 100, 3)
  love.graphics.print(string.format('%0.3f', theta))
end
```

{% love 400, 200 %}
local theta = 0

local img = love.graphics.newImage('assets/whale.png')

local function canonicalAngle(theta)
  return (theta + math.pi) % (2 * math.pi) - math.pi
end

function love.update(dt)
  theta = canonicalAngle(theta + dt)
end

function love.draw()
  love.graphics.draw(img, 100, 100, theta)
  love.graphics.draw(img, 300, 100, theta, 1, 1, img:getWidth()/2, img:getHeight()/2)
  love.graphics.circle('fill', 100, 100, 3) -- draw the center points too so you can tell what's going on
  love.graphics.circle('fill', 300, 100, 3)
  love.graphics.print(string.format('%0.3f',theta))
end
{% endlove %}

By default this rotation happens around the top left corner of the image, which can be Surprising™.  But we can fix this!  Using the offset parameters `ox` and `oy`, we can move what LOVE considers the reference point of the drawing.  The offset also affects actual placement, and the exact results of scaling and shearing.  When you use it, it's best to think of the offset as the "center" of the image (which may not be the actual center of the image itself), and then place things based on where their center should land.

Other things we can draw aren't quite as straightforward: a lot of things you can draw don't have the ability to apply rotation directly, and if we're combining a bunch of stuff to draw a thing then we'd have to do a bunch of math to get it to look right, or... we could do it with LOVE's own transforms.

The general idea for drawing with transforms is:

0. use `love.graphics.push` to save the current transform so we can get back later
1. use the various transforms (`love.graphics.rotate`, `.translate`, `.scale`, etc) to change where things will get drawn
2. draw objects as though they are centered at (0,0), normal sized, and pointed to the right.
3. use `love.graphics.pop` to undo all the transforms you set in step 1.

Here's a little demo:

```lua
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:angle() return math.atan2(self.y, self.x) end

SHIP_POLYGON = {20, 0, -15, 10, -10, 0, -15, -10}
CENTER = Vec(100, 100)

local t = 0
local x, y, theta

local function canonicalAngle(t)
  return (t + math.pi) % (2 * math.pi) - math.pi
end

-- this is the lemniscate of bernoulli.  It looks like an infinity.
-- I'm gonna move a thing along it like a path.
local function lemniscate(t)
  local s = math.sin(t)
  return Vec(1, s) * math.cos(t) / (1 + s^2)
end

-- and this is its derivative!  The derivative of position is velocity,
-- so I can get two things out of this:
-- which direction a thing following the path is going
-- and how fast that thing would be going if we did this "naturally".
-- more on that later
local function lemniscateDerivative(t)
  local c, s = math.cos(t), math.sin(t)
  return -Vec(s * (2 + c^2), 2 * s^2 - c^2) / (1 + s^2)^2
end

function love.update(dt)
  local position = lemniscate(t) * 50 + CENTER
  local velocity = lemniscateDerivative(t)
  x, y = position.x, position.y
  theta = velocity:angle()
  local speed = velocity:length()
  -- so speed tells us how fast the curve 'naturally' pushes us along
  -- but that varies a lot and looks kinda bad, so what we're doing to do is
  -- instead of advancing t by dt directly, we'll divide dt by speed
  -- so that we'll move along the curve with approximately constant speed
  -- also I use canonicalAngle here to make sure t stays reasonably small
  -- as it goes around the track
  t = canonicalAngle(t + dt / speed)
end

function love.draw()
  love.graphics.push() -- save the current transformation so we can undo what we're about to do
  love.graphics.translate(x, y) -- translate to where we want to be centered
  love.graphics.rotate(theta) -- rotate
  -- now just draw the object as though it's centered at (0,0) and pointing to the right
  love.graphics.polygon('line', SHIP_POLYGON) -- draw stuff!
  love.graphics.circle('line', 0, 20, 10)
  love.graphics.circle('line', 0, -20, 10)
  love.graphics.circle('line', -10, 40, 5)
  love.graphics.circle('line', -10, -40, 5)
  love.graphics.pop() -- undo the translation and rotation
end
```

{% love 200, 200 %}
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end

SHIP_POLYGON = {20, 0, -15, 10, -10, 0, -15, -10}
CENTER = Vec(100, 100)

local t = 0
local x, y, theta

local function canonicalAngle(t)
  return (t + math.pi) % (2 * math.pi) - math.pi
end

-- this is the trigonometric parametrization of the lemniscate of bernoulli.
-- I'm gonna move a thing along it like a path.
local function lemniscate(t)
  local s = math.sin(t)
  return Vec(1, s) * math.cos(t) / (1 + s^2)
end

-- and this is the derivative!  The derivative of position is velocity,
-- so I can get two things out of this:
-- which direction a thing following the path is going
-- and how fast that thing would be going if we did this "naturally".
-- more on that later
local function lemniscateDerivative(t)
  local c, s = math.cos(t), math.sin(t)
  return -Vec(s * (2 + c^2), 2 * s^2 - c^2) / (1 + s^2)^2
end

function love.update(dt)
  local position = lemniscate(t) * 50 + CENTER
  local velocity = lemniscateDerivative(t)
  x, y = position.x, position.y
  theta = velocity:angle()
  local speed = velocity:length()
  -- so speed tells us how fast the curve 'naturally' pushes us along
  -- but that varies a lot and looks kinda bad, so what we're doing to do is
  -- instead of advancing t by dt directly, we'll divide dt by speed
  -- so that we'll move along the curve with approximately constant speed
  -- also I use canonicalAngle here to make sure t stays reasonably small
  -- as it goes around the track
  t = canonicalAngle(t + dt / speed)
end

function love.draw()
  love.graphics.push() -- save the current transformation so we can undo what we're about to do
  love.graphics.translate(x, y) -- translate to where we want to be centered
  love.graphics.rotate(theta) -- rotate
  -- now just draw the object as though it's centered at (0,0) and pointing to the right
  love.graphics.polygon('line', SHIP_POLYGON) -- draw stuff!
  love.graphics.circle('line', 0, 20, 10)
  love.graphics.circle('line', 0, -20, 10)
  love.graphics.circle('line', -10, 40, 5)
  love.graphics.circle('line', -10, -40, 5)
  love.graphics.pop() -- undo the translation and rotation
end
{% endlove %}

## How to talk about angles

Most often when angles are discussed, they're just a number.  This is the one LOVE and most other places will use directly.  In LOVE, these numerical angles are represented in *radians*, which have a variety of useful mathematical properties.  Basically everywhere Lua and LOVE use an angle, it will be in radians: `math.tan`, `love.graphics.draw`, `love.graphics.rotate`, and everywhere else.

But sometimes using a number doesn't do that great a job.

*Vector angle* is a unit vector that forms the given angle relative to the x axis.  Equivalently, the vector angle stores the sine and cosine of the angle, instead of the angle itself.  This can be convenient in a lot of situations!  We'll cover a bunch of them as we go.

We can convert between the two:

```lua
function vecIndex:angle()
  return math.atan2(self.y, self.x)
end

local function angleVector(theta)
  return Vec(math.cos(theta), math.sin(theta))
end
```

If we have a regular vector and want to find its angle, we can use `vec:angle()` to get the numerical angle, or `vec:normalize()` to get the vector angle - though it's possible you don't need to actually normalize in certain situations! check out #doing less work.

One problem with numerical angle is that angles loop, and numbers don't.  To deal with this, it is common to find an equivalent in the range of a single cycle; the best one to use is the one that `atan2` offers, which is -π ≤ θ ≤ π.  Vector angles don't need this: they loop around naturally.

```lua
-- finds an angle equal to this one that is between -pi and pi.
local function canonicalAngle(theta)
  return (theta + math.pi) % (2 * math.pi) - math.pi
end
```

{% love 600, 600 %}
BLUE = {143/255, 169/255, 255/255}
TRANSPARENT_BLUE = {143/255, 169/255, 255/255, 1/2}
LIGHT_GREY = {214/255, 214/255, 214/255}

local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end

local theta = angleVector(0.5)

CENTER = Vec(300, 300)
RADIUS = 225
MINI_RADIUS = 50

local function halfAngle(theta)
  local s
  if theta.y >= 0 then
    s = 1
  else
    s = -1
  end
  return Vec(math.sqrt((1+theta.x)/2), s*math.sqrt((1-theta.x)/2))
end

function love.draw()
  love.graphics.setLineWidth(1)
  love.graphics.setColor(LIGHT_GREY)
  love.graphics.circle('line', CENTER.x, CENTER.y, RADIUS)
  love.graphics.line(CENTER.x, CENTER.y, CENTER.x + RADIUS, CENTER.y)
  love.graphics.setColor(TRANSPARENT_BLUE)
  love.graphics.arc("fill",CENTER.x, CENTER.y, MINI_RADIUS, 0, theta:angle())
  love.graphics.setColor(BLUE)
  love.graphics.arc("line", "open", CENTER.x, CENTER.y, MINI_RADIUS, 0, theta:angle())
  love.graphics.setLineWidth(4)
  local endpoint = CENTER + theta * RADIUS
  love.graphics.line(CENTER.x, CENTER.y, endpoint.x, endpoint.y)
  love.graphics.circle('fill', CENTER.x, CENTER.y, 2)
  love.graphics.circle('fill', endpoint.x, endpoint.y, 5)
  local ha = halfAngle(theta)
  local ha_point = CENTER + ha * MINI_RADIUS
  love.graphics.printf(string.format('%0.2f',theta:angle()), ha_point.x, ha_point.y, 100, 'left', ha:angle(), nil, nil, -5, 8)
  local justify, lr_offset, ud_offset
  if theta.x >= 0 then
    justify = 'left'
    lr_offset = -2
  else
    justify = 'right'
    lr_offset = 102
  end
  if theta.y >= 0 then 
    ud_offset = -2
  else
    ud_offset = 18
  end
  love.graphics.printf(string.format('%0.2f, %0.2f',theta.x, theta.y), endpoint.x, endpoint.y, 100, justify, nil, nil, nil, lr_offset, ud_offset)
end


function love.update(dt)
  if love.mouse.isDown(1) then
    local target = Vec(love.mouse.getPosition())
    theta = (target - CENTER):normalize()
  end
end
{% endlove %}

## Bearing

The direction from a source to a target is called the *bearing*. Just like distance all we have to do is subtract the positions and analyze that:

```lua
local function bearing(source, target)
  local offset = target - source
  return normalize(offset)
end
```

## Adding and subtracting angle

For numerical angles these are just regular addition and subtraction; for vectors it is a little more complicated.

```lua
local function addAngleVectors(z, w)
  return Vec(z.x * w.x - z.y * w.y, z.y * w.x + z.x * w.y)
end

local function subtractAngleVectors(z, w)
  return Vec(z.x * w.x + z.y * w.y, z.y * w.x - z.x * w.y)
end
```

If you're familiar with complex numbers, these formulas should be familiar: they are multiplication and division of complex numbers, though the second assumes that w is a unit complex. (if they're not the length will be wrong but the angle will still be right)

## multiplying angle

Multiplying angle is unfortunately not actually possible in vector angles (with the exception of certain fixed multiples); we'll have to convert to a numeric angle, multiply, and convert back.

```lua
local function multiplyAngle(z, x)
  return angleVector(z:angle() * x)
end
```

Time for another demo: missiles!

```lua
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end
local function crossProduct2d(a, b) return a.x * b.y - a.y * b.x end
local function addAngleVectors(a, b) return Vec(a.x * b.x - a.y * b.y, a.y * b.x + a.x * b.y) end
local function subtractAngleVectors(a, b) return Vec(a.x * b.x + a.y * b.y, a.y * b.x - a.x * b.y) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end

local missileSource = Vec(300,100) -- where do the missiles come from? (px)
local speed = 400 -- how fast are the missiles? (px/s)
local turnStartAge = 0.25 -- how long into their lifetime do they start turning? (s)
local meanLifetime = 3 -- how long do they last on average? (s)
local stdDevLifetime = 0.5 -- how much do their lifetimes vary? (s)
local turnRate = 2 * math.pi -- how far can they turn in one second? (rad)
local trailLength = 0.25 -- how long does their trail last? (s)
local explosionRadius = 10 -- how big is their explosion? (px)
local missileRadius = 2 -- how big are the actual missiles? (px)
local missileCount = 200 -- how many missiles in a volley?

local missiles = {}
local explosions

-- MOAR MISSILES
local function macrossify()
  for i = 1, missileCount do
    local theta = i * 2 * math.pi / missileCount
    local missile = {
      position = missileSource,
      heading = angleVector(theta),
      lifetime = love.math.randomNormal(stdDevLifetime, meanLifetime),
      age = 0,
      trail = { {missileSource, 0} }
    }
    table.insert(missiles, missile)
  end
end

-- collision between a capsule (aka a circle swept along a line) and a point.
-- a capsule can be described as two circles connected by a cylinder
-- so we check all of those things to see whether we collide

local function collideCapsule(a, b, radius, target)
  -- am I close to an endpoint?
  if (target - a):length() < radius or (target - b):length() < radius then
    return true
  end
  -- if not that, am I beyond the ends of the cylinder?
  if dotProduct(target - a, b - a) < 0 or dotProduct(target - b, a - b) < 0 then
    return false
  end
  -- okay am I close to the cylinder?
  local direction = (b - a):normalize()
  local ta = target - a
  local distance = (ta - direction * (dotProduct(ta, direction))):length()
  return distance < radius
end

local function process_missile(missile, target, turnAngle, dt)
  local old_position = missile.position
  if missile.age > turnStartAge then
    local bearing = (target - old_position):normalize()
    -- am I aiming closely enough to the target that I don't have to turn the whole distance?
    if dotProduct(missile.heading, bearing) > turnAngle.x then
      missile.heading = bearing
    -- if not that, is the target to my right?
    elseif crossProduct2d(missile.heading, bearing) > 0 then
      missile.heading = addAngleVectors(missile.heading, turnAngle)
    -- then it must be to my left
    else
      missile.heading = subtractAngleVectors(missile.heading, turnAngle)
    end
  end
  -- move, get older, leave some smoke
  missile.position = old_position + missile.heading * speed * dt
  missile.age = missile.age + dt
  table.insert(missile.trail, {missile.position, missile.age})
  -- should I keep living?
  return missile.age < missile.lifetime and not collideCapsule(old_position, missile.position, explosionRadius, target)
end

function love.update(dt)
  explosions = {}
  local target = Vec(love.mouse.getPosition())
  -- all the missiles use the same turning rate, so we get the amount they turn
  -- just once.
  local turnAngle = angleVector(turnRate * dt)
  -- this is a non-standard iteration method; I use it to remove things while iterating.
  local i = 1
  while missiles[i] do
    local missile = missiles[i]
    local live = process_missile(missile, target, turnAngle, dt)
    if not live then
      table.insert(explosions, missile.position)
      missiles[i] = missiles[#missiles]
      missiles[#missiles] = nil
    else
      i = i + 1
    end
  end
end

function love.draw()
  love.graphics.setColor(1,1,1)
  love.graphics.print('click or press space to fire ze missiles', 0, 0)
  love.graphics.setColor(0.5, 0.5, 0.5)
  for _, missile in ipairs(missiles) do
    local trail = {}
    for _,node in ipairs(missile.trail) do
      if node[2] >= missile.age - trailLength then
        table.insert(trail, node[1].x)
        table.insert(trail, node[1].y)
      end
    end
    love.graphics.line(trail)
  end
  love.graphics.setColor(1,1,1)
  for _, missile in ipairs(missiles) do
    love.graphics.circle('fill', missile.position.x, missile.position.y, missileRadius)
  end
  love.graphics.setColor(1,1,0.5)
  for _, explosion in ipairs(explosions) do
    love.graphics.circle('fill', explosion.x, explosion.y, explosionRadius)
  end
end

function love.keypressed(key, scancode)
  if scancode == 'space' then
    macrossify()
  end
end

function love.mousepressed()
  macrossify()
end
```

{% love 600, 600 %}
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end
local function crossProduct2d(a, b) return a.x * b.y - a.y * b.x end
local function addAngleVectors(a, b) return Vec(a.x * b.x - a.y * b.y, a.y * b.x + a.x * b.y) end
local function subtractAngleVectors(a, b) return Vec(a.x * b.x + a.y * b.y, a.y * b.x - a.x * b.y) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end

local missileSource = Vec(300,100) -- where do the missiles come from? (px)
local speed = 400 -- how fast are the missiles? (px/s)
local turnStartAge = 0.25 -- how long into their lifetime do they start turning? (s)
local meanLifetime = 3 -- how long do they last on average? (s)
local stdDevLifetime = 0.5 -- how much do their lifetimes vary? (s)
local turnRate = 2 * math.pi -- how far can they turn in one second? (rad)
local trailLength = 0.25 -- how long does their trail last? (s)
local explosionRadius = 10 -- how big is their explosion? (px)
local missileRadius = 2 -- how big are the actual missiles? (px)
local missileCount = 200 -- how many missiles in a volley?

local missiles = {}
local explosions

-- MOAR MISSILES
local function macrossify()
  for i = 1, missileCount do
    local theta = i * 2 * math.pi / missileCount
    local missile = {
      position = missileSource,
      heading = angleVector(theta),
      lifetime = love.math.randomNormal(stdDevLifetime, meanLifetime),
      age = 0,
      trail = { {missileSource, 0} }
    }
    table.insert(missiles, missile)
  end
end

-- collision between a capsule (aka a circle swept along a line) and a point.
-- a capsule can be described as two circles connected by a cylinder
-- so we check all of those things to see whether we collide

local function collideCapsule(a, b, radius, target)
  -- am I close to an endpoint?
  if (target - a):length() < radius or (target - b):length() < radius then
    return true
  end
  -- if not that, am I beyond the ends of the cylinder?
  if dotProduct(target - a, b - a) < 0 or dotProduct(target - b, a - b) < 0 then
    return false
  end
  -- okay am I close to the cylinder?
  local direction = (b - a):normalize()
  local ta = target - a
  local distance = (ta - direction * (dotProduct(ta, direction))):length()
  return distance < radius
end

local function process_missile(missile, target, turnAngle, dt)
  local old_position = missile.position
  if missile.age > turnStartAge then
    local bearing = (target - old_position):normalize()
    -- am I aiming closely enough to the target that I don't have to turn the whole distance?
    if dotProduct(missile.heading, bearing) > turnAngle.x then
      missile.heading = bearing
    -- if not that, is the target to my right?
    elseif crossProduct2d(missile.heading, bearing) > 0 then
      missile.heading = addAngleVectors(missile.heading, turnAngle)
    -- then it must be to my left
    else
      missile.heading = subtractAngleVectors(missile.heading, turnAngle)
    end
  end
  -- move, get older, leave some smoke
  missile.position = old_position + missile.heading * speed * dt
  missile.age = missile.age + dt
  table.insert(missile.trail, {missile.position, missile.age})
  -- should I keep living?
  return missile.age < missile.lifetime and not collideCapsule(old_position, missile.position, explosionRadius, target)
end

function love.update(dt)
  explosions = {}
  local target = Vec(love.mouse.getPosition())
  -- all the missiles use the same turning rate,
  -- so we get the amount they turn just once.
  local turnAngle = angleVector(turnRate * dt)
  local lastMissileSpot = 1
  for i,missile in ipairs(missiles) do
    local live = process_missile(missile, target, turnAngle, dt)
    missiles[i] = nil
    if live then
      missiles[lastMissileSpot] = missile
      lastMissileSpot = lastMissileSpot + 1
    else
      table.insert(explosions, missile.position)
    end
  end
end

function love.draw()
  love.graphics.setColor(1,1,1)
  love.graphics.print('click or press space to fire ze missiles', 0, 0)
  love.graphics.setColor(0.5, 0.5, 0.5)
  for _, missile in ipairs(missiles) do
    local trail = {}
    for _,node in ipairs(missile.trail) do
      if node[2] >= missile.age - trailLength then
        table.insert(trail, node[1].x)
        table.insert(trail, node[1].y)
      end
    end
    love.graphics.line(trail)
  end
  love.graphics.setColor(1,1,1)
  for _, missile in ipairs(missiles) do
    love.graphics.circle('fill', missile.position.x, missile.position.y, missileRadius)
  end
  love.graphics.setColor(1,1,0.5)
  for _, explosion in ipairs(explosions) do
    love.graphics.circle('fill', explosion.x, explosion.y, explosionRadius)
  end
end

function love.keypressed(key, scancode)
  if scancode == 'space' then
    macrossify()
  end
end

function love.mousepressed()
  macrossify()
end
{% endlove %}

## Rotation

The most obvious thing we can do with angle is rotate things!  

There are two ways to change angle: on the one hand, if you have the starting angle as an angle already, it's simple to just add or subtract angle to that.  If you don't, and just have a vector, it may be tempting to use `Vec:angle` and then `angleVector` together, but this isn't actually the best idea: the trigonometric functions are kind of expensive to actually use!  So it's a good idea to avoid using them more than you need to.

Instead, we can use an angle vector to rotate existing vectors, using `addAngleVectors` method above: `a` doesn't have to be a unit vector for it to work.

We only need to create a new angle vector when we actually need a different amount to turn.  If we're turning an object a varying amount (say, using dt) we'll need new angle vectors all the time; if we're using this angle to point some fixed direction relative to a turnable object (say, a space fighter's spread cannon), then we can just keep one sitting around for this purpose.

Using this rotation on positions will only rotate around (0,0).  If we want to rotate around something else, we must first move everything so the pivot point is at (0,0), then rotate, then move everything back:

```lua
local function rotateAroundPoint(target, z, pivot)
  local moved = target - pivot
  local rotated = addAngleVectors(moved, z)
  return rotated + pivot
end
```

## Doing less work

Very often the question we're trying to answer doesn't need quite as much calculation as all that.

### Ahead or behind?

For instance, if the only question we want to answer is "is the target somewhere in front of me?" then I don't need the whole vector angle: the cosine (the x coordinate) of the angle is enough, and even then the only question is whether it's more than 0 or not, so I don't even need to normalize.  This leaves just `to.x * from.x + to.y * from.y`.  This is such a common operation that it has a name: the *dot product*.

```lua
local function dotProduct(a, b)
  return a.x * b.x + a.y * b.y
end
```

then we can just do this.

```lua
-- this function is a toy.
-- you'd really just embed this condition in whatever real function you're making
local function aheadOrBehind(facing, target)
  local x = dotProduct(facing, target)
  if x > 0 then
    return 'ahead'
  elseif x < 0 then
    return 'behind'
  else
    return 'neither'
  end
end
```

### Left or right?

It's the same deal: all we need is the y coordinate (the sine) of the angle.  This one is also well known, though it's actually originally for 3d: this is the *2 dimensional cross product*.

```lua
local function crossProduct2d(a, b)
  return a.x * b.y - a.y * b.x
end

-- another toy.
local function leftOrRight(a, b)
  local y = crossProduct2d(a, b)
  if y > 0 then
    return 'right'
  elseif y < 0 then
    return 'left'
  else
    return 'neither'
  end
end
```

{% love 600, 600 %}
RANGE = 300
PROXIMITY = 25

BLUE = {143/255, 169/255, 255/255}
YELLOW = {205/255, 170/255, 66/255}
GREEN = {2/255, 116/255, 101/255}
WHITE = {1, 1, 1}

local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
function vecIndex:perp() return Vec(self.y, -self.x) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end
local function crossProduct2d(a, b) return a.x * b.y - a.y * b.x end
local function multiplyComplex(a, b) return Vec(a.x * b.x - a.y * b.y, a.y * b.x + a.x * b.y) end
local function divideUnitComplex(a, b) return Vec(a.x * b.x + a.y * b.y, a.y * b.x - a.x * b.y) end

ARROW_ANGLE = angleVector(math.rad(150))

local a = Vec(75, 150)
local b = Vec(125, -50)

local function aheadOrBehind(facing, target)
  local x = dotProduct(facing, target)
  if x > 0 then
    return 'ahead'
  elseif x < 0 then
    return 'behind'
  else
    return 'neither'
  end
end

local function leftOrRight(a, b)
  local y = crossProduct2d(a, b)
  if y > 0 then
    return 'right'
  elseif y < 0 then
    return 'left'
  else
    return 'neither'
  end
end

function love.draw()
  love.graphics.translate(RANGE, RANGE)
  -- gridlines
  love.graphics.setLineWidth(1)
  love.graphics.setColor(GREEN)
  for i = -(RANGE - 100), RANGE - 100, 100 do
    love.graphics.line(-RANGE, i, RANGE, i)
    love.graphics.line(i, -RANGE, i, RANGE)
  end
  -- axes
  love.graphics.setLineWidth(2)
  love.graphics.line(-RANGE, 0, RANGE, 0)
  love.graphics.line(0, -RANGE, 0, RANGE)
  -- vectors
  love.graphics.setLineWidth(5)
  love.graphics.setColor(BLUE)
  love.graphics.circle('fill', a.x, a.y, 5)
  love.graphics.setColor(YELLOW)
  local direction = b:normalize()
  local dot_forward_interval = direction * 20
  local dot_right_interval = dot_forward_interval:perp()
  local e1 = b + multiplyComplex(direction, ARROW_ANGLE) * 20
  local e2 = b + divideUnitComplex(direction, ARROW_ANGLE) * 20
  love.graphics.line(0, 0, b.x, b.y)
  love.graphics.line(b.x, b.y, e1.x, e1.y)
  love.graphics.line(b.x, b.y, e2.x, e2.y)
  love.graphics.circle('fill', b.x, b.y, 2.5)
  for k = -21, 21 do
    local forward_dot = dot_forward_interval * k
    local right_dot = dot_right_interval * k
    love.graphics.points(forward_dot.x, forward_dot.y, right_dot.x, right_dot.y)
  end

  love.graphics.setColor(WHITE)
  love.graphics.push()
  love.graphics.origin()
  love.graphics.print('Dot: ' .. dotProduct(b,a) .. ' ' .. aheadOrBehind(b,a), 0, 0)
  love.graphics.print('Cross: ' .. crossProduct2d(b,a) .. ' ' .. leftOrRight(b,a), 0, 20)
  love.graphics.pop()
end

local target

function love.mousepressed(x, y)
  local pos = Vec(love.graphics.inverseTransformPoint(x,y))
  if (a - pos):length() < PROXIMITY then
    target = a
  elseif (b - pos):length() < PROXIMITY then
    target = b
  end
end

function love.mousereleased()
  target = nil
end

function love.update(dt)
  if target then
    local x, y = love.graphics.inverseTransformPoint(love.mouse.getPosition())
    local squareSize = math.max(math.abs(x), math.abs(y))
    if squareSize > RANGE then
      local resize = RANGE / squareSize
      x, y = x * resize, y * resize
    end
    target.x, target.y = x, y
  end
end
{% endlove %}
### Rotate a quarter turn

Of all the possible rotations, a few are much more common than others: turning completely backwards, which can be done with simply `-z`; and a quarter turn left or right.  The angle vector for a quarter circle right turn is `Vec(0,1)`, so if we plug that into addAngleVectors and simplify, we get...

```lua
function vecIndex:perp()
  return Vec(-self.y, self.x)
end
```

Now a right turn is `z:perp()` and a left turn is `-z:perp()`.

### Other related angles

In addition to the perpendicular and opposite angles, there are other related angles we might want to use:

```lua
function vecIndex:complement() return Vec(self.y, self.x) end
function vecIndex:supplement() return Vec(-self.x, self.y) end
function vecIndex:conjugate() return Vec(self.x, -self.y) end
```

## Angle interpolation

You can also interpolate between angles!  It's a little meaner than linear interpolation, and there's some special cases to deal with.

```lua
-- Angle linear interpolation
-- like linear interpolation but it goes around the unit circle
-- a little more work would be necessary if a and b could be non-unit
-- in which case it would be called, properly, slerp
-- but we're not doing that, so life is easier
local function angleLerp(z,w,t)
  local cosTheta = dotProduct(z,w)
  -- are z and w the same direction?  if so there's nothing to do.
  -- computer arithmetic isn't perfect so we use >= to cover our bases here
  if cosTheta >= 1 then return z end
  if cosTheta <= -1 then
    -- are z and w opposite directions? break the rotation up into two parts.
    local halfway = z:perp()
    if t <= 0.5 then
      return angleLerp(z, halfway, 2*t)
    else
      return angleLerp(halfway, w, 2*t - 1)
    end
  end
  local theta = math.acos(cosTheta)
  local denominator = math.sin(theta) -- could get this without trig but i need theta anyway
  local u = math.sin((1-t) * theta) / denominator
  local v = math.sin(t * theta) / denominator
  return z * u + w * v
end
```

## Angle similarity

A very common question is whether two angles are similar: can the guard see me? is the character under the spotlight?

Angles that are similar have a small *difference*, which means that the x value of the vector angle of that difference is *large*, which means that the *dot product* of the two angles is large.  So all we have to do is calculate the dot product of the unit vectors and compare that to some threshold angle's cosine.

```lua
local function anglesAreSimilar(z, w, threshold)
  return dotProduct(z, w) >= threshold
end
```

putting a bunch of stuff together we get this.

```lua

local function isLookingToward(source, target, facing, fovCosine)
  local bearing = bearingVector(source, target)
  return anglesAreSimilar(bearing, facing, fovCosine)
end
```

Now we have the tools we need to make a little stealth game!

```lua
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end
function vecIndex:perp() return Vec(self.x, -self.y) end
local function vecMax(a,b) return Vec(math.max(a.x, b.x), math.max(a.y,b.y)) end
local function vecDivide(a,b) return Vec(a.x/b.x, a.y/b.y) end
local function vecAbs(a) return Vec(math.abs(a.x), math.abs(a.y)) end

local function addAngleVectors(a, b)
  return Vec(a.x * b.x - a.y * b.y, a.y * b.x + a.x * b.y)
end

local function subtractAngleVectors(a, b)
  return Vec(a.x * b.x + a.y * b.y, a.y * b.x - a.x * b.y)
end

local function lerp(a,b,t)
	return a + (b - a) * t
end

local function angleLerp(a,b,t)
	local cosTheta = dotProduct(a,b)
	if cosTheta >= 1 then return a end
	if cosTheta <= -1 then
		local halfway = a:perp()
		if t <= 0.5 then
			return angleLerp(a, halfway, 2*t)
		else
			return angleLerp(halfway, b, 2*t - 1)
		end
	end
	local theta = math.acos(cosTheta)
	local denominator = math.sin(theta)
	local u = math.sin((1-t) * theta) / denominator
	local v = math.sin(t * theta) / denominator
	return a * u + b * v
end

local function loopIndex(t, i) return (i - 1) % #t + 1 end

ZERO_VECTOR = Vec(0,0)

-- check to see whether a line segment and an AABB overlap.
-- a, b: endpoints of the line
-- box: a box, a table with Vecs for center and halfwidth
local function segmentAABBCollide(a, b, box)
	-- how this works:
	-- we consider the segment as a part of a line, parameterized as
	-- a + (b - a)t; the segment itself exists in points where 0 < t < 1.
	-- then we also figure out for what values of t this line meets the extended edges
	-- for the x and y coordinates respectively.
	-- the segment and box collide if there is some value of t where all three are true:
	-- that is, there is a point that is 1. on the segment, and
	-- 2. is between the extended edges in both the x and y directions.

	local velocity = b - a
	-- at what time points does the line pass the x and y coordinates respectively of the center of the box?
	local centerTime = vecDivide(box.center - a, velocity)
	-- gotta special case vertical and horizontal lines
	if velocity.x == 0 then
		-- the line is just vertical
		if math.abs(a.x - box.center.x) > box.halfwidth.x then
			-- and misses the box
			return false
		else
			-- I do this so that center_timing isn't infinite.
			-- when a velocity component is zero,
			-- the line never crosses the boundaries in that direction.
			-- so the times should be -inf and +inf, as we get from div/0.
			-- but center_timing is also either inf or nan, so subtraction
			-- will give nan either way... so I set it to zero so it works
			-- again.
			centerTime.x = 0
		end
	end
	if velocity.y == 0 then
		-- the line is just horizontal
		if math.abs(a.y - box.center.y) > box.halfwidth.y then
			return false
		else
			centerTime.y = 0
		end
	end
	-- how long does it take to go from the center line to an (extended) edge line?
	-- note this has to be positive for the early/late distinction to work correctly
	local halfwidthTime = vecAbs(vecDivide(box.halfwidth, velocity))
	-- when does the line cross the extended edges the first time for each direction?
	local earlyTime = centerTime - halfwidthTime
	-- ... second time ...
	local lateTime = centerTime + halfwidthTime

	-- intersect these three intervals!
	-- fun fact: this method also works for rays and lines defined as two points
	-- for rays, delete the 1; for lines, delete both the 0 and the 1
	local lo = math.max(0, earlyTime.x, earlyTime.y)
	local hi = math.min(1, lateTime.x, lateTime.y)
	-- does the intersection exist?
	if lo <= hi then
		-- return the endpoints of the section that overlaps
		-- I don't actually *use* this but you might!

		return lerp(a, b, lo), lerp(a, b, hi)
	else
		return false
	end
end

-- returns a number with the same magnitude as magnitude and the same sign as sign.
local function copysign(magnitude, sign)
	local result = math.abs(magnitude)
	if sign > 0 then
		return result
	elseif sign < 0 then
		return -result
	else
		return 0
	end
end

-- same deal as copysign, but it works on each component of a vector.
local function vecCopysign(magnitudes, signs)
	return Vec(copysign(magnitudes.x, signs.x), copysign(magnitudes.y, signs.y))
end

local function circleAABBCollide(circleCenter, circleRadius, box)
	-- this one is a little more sophisticated because we also need a *kickout vector*
	-- that is, a vector to add to the circle's current position to push it out of the box.
	local offset = circleCenter - box.center
	-- what we're actually going to do is flip the offset around to the positive quadrant.
	-- the whole thing is symmetric so this is safe.
	-- we'll put the signs back when we're done.
	local absOffset = vecAbs(offset)
	-- how far out of the box is the center?
	-- any direction where the center would be "in" the extended box,
	-- this would be negative, except I really want 0;
	-- that way the kickout circle "slides along" edges
	local outOfBoxNess = vecMax(ZERO_VECTOR, absOffset - box.halfwidth)
	-- on the other hand, if the center is inside the box it's all zeroes.
	if outOfBoxNess == ZERO_VECTOR then
		local bothKickouts = box.halfwidth - absOffset
		-- I'll pick the shortest direction to kick out then.
		if bothKickouts.x < bothKickouts.y then
			return Vec(copysign(bothKickouts.x + circleRadius, offset.x),0)
		else
			return Vec(0,copysign(bothKickouts.y + circleRadius, offset.y))
		end
	end
	-- how far out of the box are we?
	local length = outOfBoxNess:length()
	-- if we're too far outside then there's no collision.
	if length >= circleRadius then return false end
	-- otherwise we need to multiply the out-of-box-ness by some amount
	-- to find out how much further it needs to be kicked out so that
	-- it lands out of the box.
	local kickoutRatio = (circleRadius - length) / length
	-- now get out of symmetry land
	return vecCopysign(outOfBoxNess * kickoutRatio, offset)
end

local function sees(guard, target, blocks)
	local direction = (target - guard.pos):normalize()
	-- is the target in front of the guard?
	if dotProduct(direction, guard.facing) < PERIPHERAL.x then
		return false
	end
	-- are there blocks in the way?
	for _, block in ipairs(blocks) do
		if segmentAABBCollide(guard.pos, target, block) then
			return false
		end
	end
	return true
end

PLAYER_VELOCITY = 100
PLAYER_RADIUS = 10
PERIPHERAL = Vec(math.sqrt(3)/2, 0.5)

local levels = {
	{
		startingPosition = Vec(125,300),
		blocks = {
			{center = Vec(300,300), halfwidth = Vec(100, 100)}
		},
		guards = {
			{
				{pos = Vec(425, 300), facing = Vec(0, 1), length = 2},
				{pos = Vec(425, 425), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(425, 425), facing = Vec(-1, 0), length = 4},
				{pos = Vec(175, 425), facing = Vec(-1, 0), length = 0.25},
				{pos = Vec(175, 425), facing = Vec(0, -1), length = 4},
				{pos = Vec(175, 175), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(175, 175), facing = Vec(1, 0), length = 4},
				{pos = Vec(425, 175), facing = Vec(1, 0), length = 0.25},
				{pos = Vec(425, 175), facing = Vec(0, 1), length = 2}
			}
		}
	},
	{
		startingPosition = Vec(30,300),
		blocks = {
			{center = Vec(65,300), halfwidth = Vec(10, 75)},
			{center = Vec(200, 300), halfwidth = Vec(75, 10)},
			{center = Vec(400, 300), halfwidth = Vec(75, 10)},
			{center = Vec(535,300), halfwidth = Vec(10, 75)}
		},
		guards = {
			{
				{pos = Vec(100, 265), facing = Vec(1, 0), length = 4},
				{pos = Vec(300, 265), facing = Vec(1, 0), length = 0.5},
				{pos = Vec(300, 265), facing = Vec(1, 0), length = 0.25},
				{pos = Vec(300, 265), facing = Vec(0, 1), length = 1.4},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.5},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(300, 335), facing = Vec(-1, 0), length = 4},
				{pos = Vec(100, 335), facing = Vec(-1, 0), length = 0.5},
				{pos = Vec(100, 335), facing = Vec(-1, 0), length = 0.25},
				{pos = Vec(100, 335), facing = Vec(0, -1), length = 1.4},
				{pos = Vec(100, 265), facing = Vec(0, -1), length = 0.5},
				{pos = Vec(100, 265), facing = Vec(0, -1), length = 0.25},
			},
			{
				{pos = Vec(300, 335), facing = Vec(1, 0), length = 4},
				{pos = Vec(500, 335), facing = Vec(1, 0), length = 0.5},
				{pos = Vec(500, 335), facing = Vec(1, 0), length = 0.25},
				{pos = Vec(500, 335), facing = Vec(0, -1), length = 1.4},
				{pos = Vec(500, 265), facing = Vec(0, -1), length = 0.5},
				{pos = Vec(500, 265), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(500, 265), facing = Vec(-1, 0), length = 4},
				{pos = Vec(300, 265), facing = Vec(-1, 0), length = 0.5},
				{pos = Vec(300, 265), facing = Vec(-1, 0), length = 0.25},
				{pos = Vec(300, 265), facing = Vec(0, 1), length = 1.4},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.5},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.25},
			},
		}
	},
	{
		startingPosition = Vec(450,200),
		blocks = {
			{center = Vec(150, 260), halfwidth = Vec(45, 10)},
			{center = Vec(250, 260), halfwidth = Vec(45, 10)},
			{center = Vec(350, 260), halfwidth = Vec(45, 10)},
			{center = Vec(450, 260), halfwidth = Vec(45, 10)},
			{center = Vec(150, 340), halfwidth = Vec(45, 10)},
			{center = Vec(250, 340), halfwidth = Vec(45, 10)},
			{center = Vec(350, 340), halfwidth = Vec(45, 10)},
			{center = Vec(450, 340), halfwidth = Vec(45, 10)},
			{center = Vec(115, 300), halfwidth = Vec(10, 50)},
			{center = Vec(300, 140), halfwidth = Vec(400, 10)},
			{center = Vec(300, 460), halfwidth = Vec(400, 10)},
			{center = Vec(-5, 300), halfwidth = Vec(10, 170)},
			{center = Vec(485, 240), halfwidth = Vec(10,110)}
		},
		guards = {
			{
				{pos = Vec(200, 285), facing = Vec(0, -1), length = 2.25},
				{pos = Vec(200, 285), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 1},
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 0.25}
			},
			{
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 1},
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(400, 285), facing = Vec(0, -1), length = 2.25},
				{pos = Vec(400, 285), facing = Vec(0, -1), length = 0.25}
			},
			{
				{pos = Vec(200, 315), facing = Vec(0, 1), length = 2.25},
				{pos = Vec(200, 315), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 1},
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 0.25}
			},
			{
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 1},
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(400, 315), facing = Vec(0, 1), length = 2.25},
				{pos = Vec(400, 315), facing = Vec(0, 1), length = 0.25}
			},
		}
	},
}

local levelId = 1

local player, blocks, guards, seeLines

local function resetLevel()
	local levelStructure = levels[levelId]
	player = levelStructure.startingPosition
	blocks = levelStructure.blocks
	seeLines = {}
	guards = {}
	for _,guardRoute in ipairs(levelStructure.guards) do
		local guard = {
			pos = guardRoute[1].pos,
			facing = guardRoute[1].facing,
			phase = 1,
			time_in_phase = 0,
			route = guardRoute
		}
		table.insert(guards, guard)
	end
end

local function levelUp()
	levelId = loopIndex(levels, levelId + 1)
	resetLevel()
end

-- guard structure
-- pos: current position
-- facing: current facing vector
-- phase: the index of the phase the guard 
-- time_in_phase: the time since the guard arrived in this phase
-- route: a list of patrol locations for the guard
--  pos: the position at the start of this phase
--  facing: the facing at the start of this phase
--  length: the time until it arrives at the next phase

local function updateGuard(guard,dt)
  guard.time_in_phase = guard.time_in_phase + dt
  while guard.time_in_phase > guard.route[guard.phase].length do
	guard.time_in_phase = guard.time_in_phase - guard.route[guard.phase].length
	guard.phase = loopIndex(guard.route, guard.phase + 1)
  end
  local thisPhase = guard.route[guard.phase]
  local nextPhase = guard.route[loopIndex(guard.route, guard.phase + 1)]
  local t = guard.time_in_phase / thisPhase.length
  guard.pos = lerp(thisPhase.pos, nextPhase.pos, t)
  guard.facing = angleLerp(thisPhase.facing, nextPhase.facing, t)
end

function love.update(dt)
	if #seeLines > 0 then -- seelines only has anything when you've been caught
		return -- so it's the "game over" marker.  nothing happens in the gameover state
	end
	local move = Vec(0,0) -- we edit this in place so we don't want to use ZERO_VECTOR
	if love.keyboard.isScancodeDown('left') or love.keyboard.isScancodeDown('a') then
		move.x = move.x - 1
	end
	if love.keyboard.isScancodeDown('right') or love.keyboard.isScancodeDown('d') then
		move.x = move.x + 1
	end
	if love.keyboard.isScancodeDown('up') or love.keyboard.isScancodeDown('w') then
		move.y = move.y - 1
	end
	if love.keyboard.isScancodeDown('down') or love.keyboard.isScancodeDown('s') then
		move.y = move.y + 1
	end
	if move ~= ZERO_VECTOR then
		move = move:normalize()
	end
	local movement = move * PLAYER_VELOCITY * dt
	player = player + movement
	for _,block in ipairs(blocks) do
		local kickout = circleAABBCollide(player, PLAYER_RADIUS, block)
		if kickout then
			player = player + kickout
		end
	end
	for g,guard in ipairs(guards) do
		updateGuard(guard,dt)
		if sees(guard, player, blocks) then
			table.insert(seeLines,g)
		end
	end
	if player.x > 550 then
		levelUp()
	end
end

function love.draw()
	love.graphics.setColor(0,0.25,0)
	love.graphics.rectangle('fill', 560,0,600,600)
	love.graphics.setColor(1,1,1)
	love.graphics.circle('line', player.x, player.y, PLAYER_RADIUS)
	for _,block in ipairs(blocks) do
		local tl = block.center - block.halfwidth
		local wh = block.halfwidth * 2
		love.graphics.rectangle('line', tl.x, tl.y, wh.x, wh.y)
	end
	love.graphics.setColor(1,1,0)
	for _,guard in ipairs(guards) do
		love.graphics.circle('line', guard.pos.x, guard.pos.y, 10)
		local r = addAngleVectors(guard.facing, PERIPHERAL)
		love.graphics.line(guard.pos.x, guard.pos.y, guard.pos.x + r.x * 10, guard.pos.y + r.y * 10)
		local l = subtractAngleVectors(guard.facing, PERIPHERAL)
		love.graphics.line(guard.pos.x, guard.pos.y, guard.pos.x + l.x * 10, guard.pos.y + l.y * 10)
	end
	for _,guardIndex in ipairs(seeLines) do
		local guard = guards[guardIndex]
		love.graphics.line(guard.pos.x, guard.pos.y, player.x, player.y)
	end
	if #seeLines > 0 then
		love.graphics.printf("Press a key to retry", 200, 100, 200, 'center')
	end
end

function love.keypressed()
	if #seeLines > 0 then
		resetLevel()
	end
end

resetLevel()
```

{% love 600, 600 %}
local vecIndex = {}
local vecMeta = {__index = vecIndex}
function Vec(x, y) return setmetatable({x = x, y = y}, vecMeta) end
function vecMeta:__add(other) return Vec(self.x + other.x, self.y + other.y) end
function vecMeta:__sub(other) return Vec(self.x - other.x, self.y - other.y) end
function vecMeta:__mul(other) return Vec(self.x * other, self.y * other) end
function vecMeta:__div(other) return Vec(self.x / other, self.y / other) end
function vecMeta:__unm() return Vec(-self.x, -self.y) end
function vecMeta:__eq(other) return self.x == other.x and self.y == other.y end
function vecIndex:length() return math.sqrt(self.x^2 + self.y^2) end
function vecIndex:normalize() return self / self:length() end
function vecIndex:angle() return math.atan2(self.y, self.x) end
local function angleVector(theta) return Vec(math.cos(theta), math.sin(theta)) end
local function dotProduct(a, b) return a.x * b.x + a.y * b.y end
function vecIndex:perp() return Vec(self.x, -self.y) end
local function vecMax(a,b) return Vec(math.max(a.x, b.x), math.max(a.y,b.y)) end
local function vecDivide(a,b) return Vec(a.x/b.x, a.y/b.y) end
local function vecAbs(a) return Vec(math.abs(a.x), math.abs(a.y)) end

local function addAngleVectors(a, b)
  return Vec(a.x * b.x - a.y * b.y, a.y * b.x + a.x * b.y)
end

local function subtractAngleVectors(a, b)
  return Vec(a.x * b.x + a.y * b.y, a.y * b.x - a.x * b.y)
end

local function lerp(a,b,t)
	return a + (b - a) * t
end

local function angleLerp(a,b,t)
	local cosTheta = dotProduct(a,b)
	if cosTheta >= 1 then return a end
	if cosTheta <= -1 then
		local halfway = a:perp()
		if t <= 0.5 then
			return angleLerp(a, halfway, 2*t)
		else
			return angleLerp(halfway, b, 2*t - 1)
		end
	end
	local theta = math.acos(cosTheta)
	local denominator = math.sin(theta)
	local u = math.sin((1-t) * theta) / denominator
	local v = math.sin(t * theta) / denominator
	return a * u + b * v
end

local function loopIndex(t, i) return (i - 1) % #t + 1 end

ZERO_VECTOR = Vec(0,0)

-- check to see whether a line segment and an AABB overlap.
-- a, b: endpoints of the line
-- box: a box, a table with Vecs for center and halfwidth
local function segmentAABBCollide(a, b, box)
	-- how this works:
	-- we consider the segment as a part of a line, parameterized as
	-- a + (b - a)t; the segment itself exists in points where 0 < t < 1.
	-- then we also figure out for what values of t this line meets the extended edges
	-- for the x and y coordinates respectively.
	-- the segment and box collide if there is some value of t where all three are true:
	-- that is, there is a point that is 1. on the segment, and
	-- 2. is between the extended edges in both the x and y directions.

	local velocity = b - a
	-- at what time points does the line pass the x and y coordinates respectively of the center of the box?
	local centerTime = vecDivide(box.center - a, velocity)
	-- gotta special case vertical and horizontal lines
	if velocity.x == 0 then
		-- the line is just vertical
		if math.abs(a.x - box.center.x) > box.halfwidth.x then
			-- and misses the box
			return false
		else
			-- I do this so that center_timing isn't infinite.
			-- when a velocity component is zero,
			-- the line never crosses the boundaries in that direction.
			-- so the times should be -inf and +inf, as we get from div/0.
			-- but center_timing is also either inf or nan, so subtraction
			-- will give nan either way... so I set it to zero so it works
			-- again.
			centerTime.x = 0
		end
	end
	if velocity.y == 0 then
		-- the line is just horizontal
		if math.abs(a.y - box.center.y) > box.halfwidth.y then
			return false
		else
			centerTime.y = 0
		end
	end
	-- how long does it take to go from the center line to an (extended) edge line?
	-- note this has to be positive for the early/late distinction to work correctly
	local halfwidthTime = vecAbs(vecDivide(box.halfwidth, velocity))
	-- when does the line cross the extended edges the first time for each direction?
	local earlyTime = centerTime - halfwidthTime
	-- ... second time ...
	local lateTime = centerTime + halfwidthTime

	-- intersect these three intervals!
	-- fun fact: this method also works for rays and lines defined as two points
	-- for rays, delete the 1; for lines, delete both the 0 and the 1
	local lo = math.max(0, earlyTime.x, earlyTime.y)
	local hi = math.min(1, lateTime.x, lateTime.y)
	-- does the intersection exist?
	if lo <= hi then
		-- return the endpoints of the section that overlaps
		-- I don't actually *use* this but you might!

		return lerp(a, b, lo), lerp(a, b, hi)
	else
		return false
	end
end

-- returns a number with the same magnitude as magnitude and the same sign as sign.
local function copysign(magnitude, sign)
	local result = math.abs(magnitude)
	if sign > 0 then
		return result
	elseif sign < 0 then
		return -result
	else
		return 0
	end
end

-- same deal as copysign, but it works on each component of a vector.
local function vecCopysign(magnitudes, signs)
	return Vec(copysign(magnitudes.x, signs.x), copysign(magnitudes.y, signs.y))
end

local function circleAABBCollide(circleCenter, circleRadius, box)
	-- this one is a little more sophisticated because we also need a *kickout vector*
	-- that is, a vector to add to the circle's current position to push it out of the box.
	local offset = circleCenter - box.center
	-- what we're actually going to do is flip the offset around to the positive quadrant.
	-- the whole thing is symmetric so this is safe.
	-- we'll put the signs back when we're done.
	local absOffset = vecAbs(offset)
	-- how far out of the box is the center?
	-- any direction where the center would be "in" the extended box,
	-- this would be negative, except I really want 0;
	-- that way the kickout circle "slides along" edges
	local outOfBoxNess = vecMax(ZERO_VECTOR, absOffset - box.halfwidth)
	-- on the other hand, if the center is inside the box it's all zeroes.
	if outOfBoxNess == ZERO_VECTOR then
		local bothKickouts = box.halfwidth - absOffset
		-- I'll pick the shortest direction to kick out then.
		if bothKickouts.x < bothKickouts.y then
			return Vec(copysign(bothKickouts.x + circleRadius, offset.x),0)
		else
			return Vec(0,copysign(bothKickouts.y + circleRadius, offset.y))
		end
	end
	-- how far out of the box are we?
	local length = outOfBoxNess:length()
	-- if we're too far outside then there's no collision.
	if length >= circleRadius then return false end
	-- otherwise we need to multiply the out-of-box-ness by some amount
	-- to find out how much further it needs to be kicked out so that
	-- it lands out of the box.
	local kickoutRatio = (circleRadius - length) / length
	-- now get out of symmetry land
	return vecCopysign(outOfBoxNess * kickoutRatio, offset)
end

local function sees(guard, target, blocks)
	local direction = (target - guard.pos):normalize()
	-- is the target in front of the guard?
	if dotProduct(direction, guard.facing) < PERIPHERAL.x then
		return false
	end
	-- are there blocks in the way?
	for _, block in ipairs(blocks) do
		if segmentAABBCollide(guard.pos, target, block) then
			return false
		end
	end
	return true
end

PLAYER_VELOCITY = 100
PLAYER_RADIUS = 10
PERIPHERAL = Vec(math.sqrt(3)/2, 0.5)

local levels = {
	{
		startingPosition = Vec(125,300),
		blocks = {
			{center = Vec(300,300), halfwidth = Vec(100, 100)}
		},
		guards = {
			{
				{pos = Vec(425, 300), facing = Vec(0, 1), length = 2},
				{pos = Vec(425, 425), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(425, 425), facing = Vec(-1, 0), length = 4},
				{pos = Vec(175, 425), facing = Vec(-1, 0), length = 0.25},
				{pos = Vec(175, 425), facing = Vec(0, -1), length = 4},
				{pos = Vec(175, 175), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(175, 175), facing = Vec(1, 0), length = 4},
				{pos = Vec(425, 175), facing = Vec(1, 0), length = 0.25},
				{pos = Vec(425, 175), facing = Vec(0, 1), length = 2}
			}
		}
	},
	{
		startingPosition = Vec(30,300),
		blocks = {
			{center = Vec(65,300), halfwidth = Vec(10, 75)},
			{center = Vec(200, 300), halfwidth = Vec(75, 10)},
			{center = Vec(400, 300), halfwidth = Vec(75, 10)},
			{center = Vec(535,300), halfwidth = Vec(10, 75)}
		},
		guards = {
			{
				{pos = Vec(100, 265), facing = Vec(1, 0), length = 4},
				{pos = Vec(300, 265), facing = Vec(1, 0), length = 0.5},
				{pos = Vec(300, 265), facing = Vec(1, 0), length = 0.25},
				{pos = Vec(300, 265), facing = Vec(0, 1), length = 1.4},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.5},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(300, 335), facing = Vec(-1, 0), length = 4},
				{pos = Vec(100, 335), facing = Vec(-1, 0), length = 0.5},
				{pos = Vec(100, 335), facing = Vec(-1, 0), length = 0.25},
				{pos = Vec(100, 335), facing = Vec(0, -1), length = 1.4},
				{pos = Vec(100, 265), facing = Vec(0, -1), length = 0.5},
				{pos = Vec(100, 265), facing = Vec(0, -1), length = 0.25},
			},
			{
				{pos = Vec(300, 335), facing = Vec(1, 0), length = 4},
				{pos = Vec(500, 335), facing = Vec(1, 0), length = 0.5},
				{pos = Vec(500, 335), facing = Vec(1, 0), length = 0.25},
				{pos = Vec(500, 335), facing = Vec(0, -1), length = 1.4},
				{pos = Vec(500, 265), facing = Vec(0, -1), length = 0.5},
				{pos = Vec(500, 265), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(500, 265), facing = Vec(-1, 0), length = 4},
				{pos = Vec(300, 265), facing = Vec(-1, 0), length = 0.5},
				{pos = Vec(300, 265), facing = Vec(-1, 0), length = 0.25},
				{pos = Vec(300, 265), facing = Vec(0, 1), length = 1.4},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.5},
				{pos = Vec(300, 335), facing = Vec(0, 1), length = 0.25},
			},
		}
	},
	{
		startingPosition = Vec(450,200),
		blocks = {
			{center = Vec(150, 260), halfwidth = Vec(45, 10)},
			{center = Vec(250, 260), halfwidth = Vec(45, 10)},
			{center = Vec(350, 260), halfwidth = Vec(45, 10)},
			{center = Vec(450, 260), halfwidth = Vec(45, 10)},
			{center = Vec(150, 340), halfwidth = Vec(45, 10)},
			{center = Vec(250, 340), halfwidth = Vec(45, 10)},
			{center = Vec(350, 340), halfwidth = Vec(45, 10)},
			{center = Vec(450, 340), halfwidth = Vec(45, 10)},
			{center = Vec(115, 300), halfwidth = Vec(10, 50)},
			{center = Vec(300, 140), halfwidth = Vec(400, 10)},
			{center = Vec(300, 460), halfwidth = Vec(400, 10)},
			{center = Vec(-5, 300), halfwidth = Vec(10, 170)},
			{center = Vec(485, 240), halfwidth = Vec(10,110)}
		},
		guards = {
			{
				{pos = Vec(200, 285), facing = Vec(0, -1), length = 2.25},
				{pos = Vec(200, 285), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 1},
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 0.25}
			},
			{
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 1},
				{pos = Vec(300, 285), facing = Vec(0, -1), length = 0.25},
				{pos = Vec(400, 285), facing = Vec(0, -1), length = 2.25},
				{pos = Vec(400, 285), facing = Vec(0, -1), length = 0.25}
			},
			{
				{pos = Vec(200, 315), facing = Vec(0, 1), length = 2.25},
				{pos = Vec(200, 315), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 1},
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 0.25}
			},
			{
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 1},
				{pos = Vec(300, 315), facing = Vec(0, 1), length = 0.25},
				{pos = Vec(400, 315), facing = Vec(0, 1), length = 2.25},
				{pos = Vec(400, 315), facing = Vec(0, 1), length = 0.25}
			},
		}
	},
}

local levelId = 1

local player, blocks, guards, seeLines

local function resetLevel()
	local levelStructure = levels[levelId]
	player = levelStructure.startingPosition
	blocks = levelStructure.blocks
	seeLines = {}
	guards = {}
	for _,guardRoute in ipairs(levelStructure.guards) do
		local guard = {
			pos = guardRoute[1].pos,
			facing = guardRoute[1].facing,
			phase = 1,
			time_in_phase = 0,
			route = guardRoute
		}
		table.insert(guards, guard)
	end
end

local function levelUp()
	levelId = loopIndex(levels, levelId + 1)
	resetLevel()
end

-- guard structure
-- pos: current position
-- facing: current facing vector
-- phase: the index of the phase the guard is *exiting*
-- time_in_phase: the time since the guard arrived in this phase
-- route: a list of patrol locations for the guard
--  pos: the position at the start of this phase
--  facing: the facing at the start of this phase
--  length: the time until it arrives at the next phase

local function updateGuard(guard,dt)
  guard.time_in_phase = guard.time_in_phase + dt
  while guard.time_in_phase > guard.route[guard.phase].length do
	guard.time_in_phase = guard.time_in_phase - guard.route[guard.phase].length
	guard.phase = loopIndex(guard.route, guard.phase + 1)
  end
  local thisPhase = guard.route[guard.phase]
  local nextPhase = guard.route[loopIndex(guard.route, guard.phase + 1)]
  local t = guard.time_in_phase / thisPhase.length
  guard.pos = lerp(thisPhase.pos, nextPhase.pos, t)
  guard.facing = angleLerp(thisPhase.facing, nextPhase.facing, t)
end

function love.update(dt)
	if #seeLines > 0 then -- seelines only has anything when you've been caught
		return -- so it's the "game over" marker.  nothing happens in the gameover state
	end
	local move = Vec(0,0) -- we edit this in place so we don't want to use ZERO_VECTOR
	if love.keyboard.isScancodeDown('left') or love.keyboard.isScancodeDown('a') then
		move.x = move.x - 1
	end
	if love.keyboard.isScancodeDown('right') or love.keyboard.isScancodeDown('d') then
		move.x = move.x + 1
	end
	if love.keyboard.isScancodeDown('up') or love.keyboard.isScancodeDown('w') then
		move.y = move.y - 1
	end
	if love.keyboard.isScancodeDown('down') or love.keyboard.isScancodeDown('s') then
		move.y = move.y + 1
	end
	if move ~= ZERO_VECTOR then
		move = move:normalize()
	end
	local movement = move * PLAYER_VELOCITY * dt
	player = player + movement
	for _,block in ipairs(blocks) do
		local kickout = circleAABBCollide(player, PLAYER_RADIUS, block)
		if kickout then
			player = player + kickout
		end
	end
	for g,guard in ipairs(guards) do
		updateGuard(guard,dt)
		if sees(guard, player, blocks) then
			table.insert(seeLines,g)
		end
	end
	if player.x > 550 then
		levelUp()
	end
end

function love.draw()
	love.graphics.setColor(0,0.25,0)
	love.graphics.rectangle('fill', 560,0,600,600)
	love.graphics.setColor(1,1,1)
	love.graphics.circle('line', player.x, player.y, PLAYER_RADIUS)
	for _,block in ipairs(blocks) do
		local tl = block.center - block.halfwidth
		local wh = block.halfwidth * 2
		love.graphics.rectangle('line', tl.x, tl.y, wh.x, wh.y)
	end
	love.graphics.setColor(1,1,0)
	for _,guard in ipairs(guards) do
		love.graphics.circle('line', guard.pos.x, guard.pos.y, 10)
		local r = addAngleVectors(guard.facing, PERIPHERAL)
		love.graphics.line(guard.pos.x, guard.pos.y, guard.pos.x + r.x * 10, guard.pos.y + r.y * 10)
		local l = subtractAngleVectors(guard.facing, PERIPHERAL)
		love.graphics.line(guard.pos.x, guard.pos.y, guard.pos.x + l.x * 10, guard.pos.y + l.y * 10)
	end
	for _,guardIndex in ipairs(seeLines) do
		local guard = guards[guardIndex]
		love.graphics.line(guard.pos.x, guard.pos.y, player.x, player.y)
	end
	if #seeLines > 0 then
		love.graphics.printf("Press a key to retry", 200, 100, 200, 'center')
	end
end

function love.keypressed()
	if #seeLines > 0 then
		resetLevel()
	end
end

resetLevel()
{% endlove %}