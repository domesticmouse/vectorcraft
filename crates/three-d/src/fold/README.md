# crates/three-d/src/fold

## Overview
The `fold` module implements 3D die-cut folding kinematics and software rasterization for `vectorcraft-three-d`. `pose.rs` converts a 2D flat `Blank` (panels and hinges) into a 3D `Folded` assembly by constructing a deterministic breadth-first spanning tree of hinges rooted at a chosen base panel, rotating child panels around hinge axes by `angle * amount`, measuring loop-closure gaps at full fold, and detecting 3D panel-through-panel intersections.

`raster.rs` projects and scanline-fills the resulting `Folded` panels into a CPU `Image` with per-pixel depth testing and 1-based panel picking IDs. It builds projective forward/inverse homographies per panel, clips against a near plane under perspective, applies directional lighting to the inside or outside board surfaces, and samples a mipmapped premultiplied RGBA `Print` texture using per-pixel footprint estimation without texture seams.

## Interface
- [pose.rs:MAX_POLYGON_POINTS] Public constant (1 << 16) capping flattened outline points per panel.
- [pose.rs:flat] Crate-internal helper fn(Point) -> [f64; 3] mapping document coordinates to [x, -y, 0.0].
- [pose.rs:Pose] Public 3D rigid transform struct (m: [[f64; 3]; 3], t: [f64; 3]) with Pose::IDENTITY, Pose::apply, Pose::turn, Pose::place, and Pose::normal.
- [pose.rs:FoldedPanel] Public struct holding `pose: Pose`, `local: Pose`, `parent: Option<usize>`, and `depth: usize`.
- [pose.rs:FoldedHinge] Public struct holding `a: usize`, `b: usize`, `angle: f64`, `tree: bool`, `closes: bool`, and `gap: f64`.
- [pose.rs:Stack] Public struct holding `root: usize`, `parent: Vec<Option<usize>>`, `order: Vec<usize>`, and `toward_parent: Vec<Option<[f64; 3]>>` for plane-stacking fold order.
- [pose.rs:Folded] Public struct holding `base: usize`, `panels: Vec<FoldedPanel>`, `order: Vec<usize>`, `hinges: Vec<FoldedHinge>`, `collisions: Vec<(usize, usize)>`, `stack: Stack`, and `origin: [f64; 3]`.
- [pose.rs:panel_at] Public fn(&Blank, Point) -> Option<usize> returning the first panel containing a document point.
- [pose.rs:pick] Public fn(&[Blank], Option<Point>) -> Option<(usize, usize)> selecting a (blank, panel) pair by hit point or largest-area blank base panel.
- [pose.rs:fold] Public fn(&Blank, Option<usize>, f64, f64) -> Option<Folded> computing folded poses, hinge gaps, and panel collisions.
- [pose.rs:polygon] Public fn(&PathData, f64) -> Option<Vec<Vec<Point>>> flattening a path into closed rings within MAX_POLYGON_POINTS.
- [raster.rs:MAX_SIDE] Public constant (4096) bounding image and print raster dimensions.
- [raster.rs:MAX_PIXELS] Public constant (1 << 21) bounding total rendered view pixels.
- [raster.rs:Camera] Public view configuration struct (width, height, rotate_x, rotate_y, scale, pan, perspective, center) with Camera::to_view.
- [raster.rs:Level] Public mipmap level struct (width: u32, height: u32, pixels: Vec<u8>) in premultiplied RGBA.
- [raster.rs:Print] Public mipmapped flat artwork struct (region: Rect, levels: Vec<Level>) with Print::new.
- [raster.rs:Scene] Public borrow struct (blank, folded, print, inside, outside, camera) passed to render.
- [raster.rs:Image] Public rendered output struct (width, height, pixels: Vec<u8>, panels: Vec<u16>) with Image::panel_at.
- [raster.rs:bounds] Public fn(&Blank, &Folded) -> Option<([f64; 3], [f64; 3])> computing the 3D AABB of a folded blank.
- [raster.rs:render] Public fn(&Scene) -> Option<Image> software-rasterizing a folded blank and optional print into RGBA and panel-ID buffers.

## Invariants
- [pose.rs:fold] Returns None if no base panel exists, base >= blank.panels.len(), or !(0.0..=1.0).contains(&amount); non-finite or <= 0.0 tolerance defaults to 0.01.
- [pose.rs:fold] Hinges per panel are sorted deterministically by ordered endpoint coordinates [s.y, s.x, e.y, e.x] (total_cmp) then hinge index, and traversed BFS from base in place() with unreached panels placed last at Pose::IDENTITY (parent: None, depth: 0).
- [pose.rs:fold] Closing hinge gaps and closes flags are always evaluated at full fold (amount == 1.0); tree hinges always have gap == 0.0 and closes == true, while non-tree hinges close when gap <= tolerance.max(0.005 * h.from.distance(h.to)).
- [pose.rs:polygon] Rejects (returns None) paths whose flattened vertex count exceeds MAX_POLYGON_POINTS (65536) or contain non-finite coordinates, and drops rings with fewer than 3 points.
- [pose.rs:collisions] Excludes directly hinged panel pairs, AABB-disjoint pairs (beyond tolerance), and coplanar/parallel panels (cross-product length NaN or <= 1e-9); reports intersecting pairs (i, j) with i < j when intersection spans overlap by > tolerance.
- [raster.rs:Camera::usable] render() returns None unless all camera floats are finite, scale > 0.0, width and height are in 1..=MAX_SIDE (4096), and width * height <= MAX_PIXELS (1 << 21).
- [raster.rs:Camera::eye] Perspective projection activates only when 0.0 < perspective < 180.0 with finite positive focal length and eye distance; rings are clipped against w · (u, v, 1) >= eye * NEAREST (1e-3).
- [raster.rs:Print::new] Returns None unless width and height are in 1..=MAX_SIDE, region has positive finite width/height, and pixels.len() == width * height * 4; constructs a mip chain halving via div_ceil(2) down to 1x1.
- [raster.rs:invert] Discards panels whose 3x3 projective map has non-finite determinant, |det| <= 1e-300, or non-finite inverse entries.
- [raster.rs:render] Image::panels encodes 0 for background and 1-based panel indices (clamped to u16::MAX); `Fill::span` compares exact plane depth via `total_cmp`, then plane id (`planes`), then `tie_ranks` rank, then 1-based panel index.
- [raster.rs:planes] Groups panels into coplanar equivalence classes within `PARALLEL` (`1e-9`) and `COPLANAR` (`16.0 * f64::EPSILON`) scaled by hinge depth and local extent, or assigns a single plane `0` when `panels.len() > MAX_PANELS`.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-three-d`
