# grenades

<img src="media/clip.webp" width="100%">

frag, flash, smoke and molotov. the grenade is simulated on the server step by step with spherecasts, it bounces depending the angle of what it hits, rolls on the floor with friction and stops.

the impact ones explode on touch after a short arm time, the others wait the fuse. the molotov leaves fire on the floor that keeps burning for a while.

### flight and bounce

```lua
local function reflect(v: Vector3, n: Vector3, bounce: number): Vector3
	local into = v:Dot(n)
	local normal = n * into
	local slide = v - normal
	return slide * (0.55 + bounce * 0.4) - normal * bounce
end

local function fly(f: Flight, dt: number, params: RaycastParams): (Event, RaycastResult?)
	local g = Vector3.new(0, -Workspace.Gravity * Grenades.GRAVITY, 0)
	local nextVel = f.vel + g * dt
	local step = (f.vel + nextVel) * 0.5 * dt
	if step.Magnitude < 1e-4 then
		f.vel = nextVel
		return "air", nil
	end
	local hit = Workspace:Spherecast(f.pos, Grenades.RADIUS, step, params)
	if not hit then
		f.pos += step
		f.vel = nextVel
		return "air", nil
	end
	f.pos = hit.Position + hit.Normal * Grenades.RADIUS
	if f.spec.impact and os.clock() - f.born >= Grenades.ARM then
		return "hit", hit
	end
	local out = reflect(nextVel, hit.Normal, math.max(f.spec.bounce, 0.25))
	if hit.Normal.Y > GROUND_UP and math.abs(out.Y) < SETTLE then
		f.vel = Vector3.new(out.X, 0, out.Z)
		f.mode = ROLL
		return "roll", hit
	end
	f.vel = out
	return "bounce", hit
end
```

the full source is private, here are only some parts so u can see how i write it. all rights reserved.
