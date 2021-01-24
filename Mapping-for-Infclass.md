

### Checklist

- Check the map with map details switched off (toggle `Show map details` in the `map view options` on the top/right)
- Take care to move all (not important for the gameplay) decorations to high-details layers

## How-To

### How to decorate infclass zones?

Create a new map group (it makes sense to use a special group for that; consider it as a convention). On the left bottom panel: `Background Layers` -> `Add background group`. Name the group "infclass_objects" (a convention).

#### Bonus zone

1. `Add Object Layer` to the zones group ("infclass_objects")

2. Select the new layer

3. Select `Line Drawer` tool

4. Draw (draft) a closed polygon around the bonus zone

5. Ensure that that the object `Path type` to `Closed`

6. Set the polygon `Style` to `env_infclass/bonusZone`

7. Enable `Align to the grid` and toggle (turn on) `Show/hide grid`

8. Select `Vertex Editor` tool

9. Align (fix the position) of the polygon vertices
