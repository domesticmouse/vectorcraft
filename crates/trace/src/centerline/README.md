# crates/trace/src/centerline

## Overview
This module implements the raster-to-skeleton pipeline for centerline vectorization in `crates/trace/src/centerline`. First, `distance.rs` computes exact squared Euclidean distance transforms over validated crops using Felzenszwalb & Huttenlocher's separable lower-envelope parabola algorithm, providing both background-to-foreground distances (`squared`) and distances to arbitrary seed masks (`to_seeds`).

Next, `thin.rs` reduces foreground bitmaps in `Grid` to 1-pixel-wide skeletons in place via bounded Guo–Hall A1 thinning rounds (tracking only pixels whose 8-neighbourhood changed) followed by up to four Yokoi-connectivity staircase-removal passes. Finally, `graph.rs` converts the thinned `Grid` and squared distance field into a topological `Graph` of `Node`s and `Branch`es (`build`) under strict node/branch count budgets, and cleans up thinning artefacts (`Graph::simplify`) through iterative spur/loop pruning, overlapping/split junction merging, and degree-2 run joining.

## Interface
- [distance.rs:squared] pub(super) fn squared(mask: &[bool], w: usize, h: usize) -> Option<Vec<f32>> — exact squared Euclidean distance from on-pixels to nearest off-pixel for a paper-bordered crop.
- [distance.rs:to_seeds] pub(super) fn to_seeds(seeds: &[bool], w: usize, h: usize) -> Option<Vec<f32>> — exact squared Euclidean distance from every pixel in a crop to the nearest true pixel in seeds.
- [graph.rs:Node] pub(super) struct Node { pub pos: Point, pub r: f64, pub junction: bool } — skeleton vertex (line end or merged junction) with maximal-disc radius r.
- [graph.rs:Branch] pub(super) struct Branch { pub pts: Vec<Point>, pub d: Vec<f64>, pub ends: [Option<usize>; 2], pub closed: bool } — skeleton pixel chain between endpoints (or a closed/open ring when ends are None).
- [graph.rs:Branch::length] pub(super) fn length(&self) -> f64 — Euclidean polyline length of a branch, including closing segment when closed is true.
- [graph.rs:Graph] pub(super) struct Graph { pub nodes: Vec<Node>, pub branches: Vec<Branch> } — centerline skeleton graph representation.
- [graph.rs:build] pub(super) fn build(g: &Grid, dist: &[f32]) -> Option<Graph> — constructs a Graph from a thinned Grid and its squared distance field.
- [graph.rs:Graph::degrees] pub(super) fn degrees(&self) -> Option<Vec<usize>> — computes branch-endpoint degree for each node in the graph.
- [graph.rs:Graph::simplify] pub(super) fn simplify(&mut self, stroke_width: f64) -> Option<()> — iteratively prunes spurs/tiny loops, merges split junctions, and joins through degree-2 nodes.
- [thin.rs:thin] pub(super) fn thin(g: &mut Grid) — thins a Grid in place using Guo–Hall A1 rounds followed by staircase pixel removal.

## Invariants
- [distance.rs:squared] Requires super::crop_size(w, h) to succeed, mask.len() == size, and all 1-pixel border pixels of mask to be false (paper), returning None otherwise.
- [distance.rs:to_seeds] Requires super::crop_size(w, h) to succeed and seeds.len() == size, returning None otherwise; unseeded crops yield FAR-valued distances rather than failing.
- [graph.rs:build_with_limits] Requires super::crop_size(g.w, g.h) to succeed, g.on.len() == n, dist.len() == n, every dist entry to be finite and >= 0.0, and every on pixel to satisfy g.is_interior(i), returning None otherwise.
- [graph.rs:MAX_NODES] Node count during graph construction is capped at max_nodes.min(MAX_NODES) where MAX_NODES == 200_000; exceeding this returns None.
- [graph.rs:MAX_BRANCHES] Branch count during graph construction is capped at limit.min(MAX_BRANCHES) where MAX_BRANCHES == 200_000; exceeding this returns None.
- [graph.rs:build_nodes] Isolated on-pixels with degree 0 are omitted from Graph::nodes; node radius r is clamped via (dval(best) - 0.5).max(0.5).
- [graph.rs:add_node_branches] Pixel walks are bounded by guard = visited.len() and return None if guard reaches 0.
- [graph.rs:add_ring_branches] Ring pixel walks are bounded by guard = visited.len() and return None if guard reaches 0.
- [graph.rs:Graph::simplify] Returns None if !stroke_width.is_finite() || stroke_width <= 0.0 || self.nodes.len() > MAX_NODES || self.branches.len() > MAX_BRANCHES; executes at most 32 prune/merge/join iterations and clears node.junction for nodes left with degree <= 1.
- [graph.rs:Graph::prune] Uses spur_min = 2.0 and spur_k = 0.5; drops self-loops shorter than 2.0 * r + 2.0 and degree-1 spurs attached to degree >= 3 forks shorter than r + max(2.0, 0.5 * min(2.0 * r, stroke_width)).
- [graph.rs:Graph::merge_junctions] Merges degree >= 3 node pairs connected by bridges shorter than ra + rc + 2.0, or degree-3 pairs with bridge <= 8.0 * max(ra, rc) + 6.0 whose remaining arms align within 25 degrees.
- [thin.rs:guo_hall_rounds] Thinning is bounded to at most g.w + g.h rounds and only modifies interior on-pixels (g.is_interior(i)).
- [thin.rs:staircase] Staircase removal runs at most 4 scan-order passes and only removes pixels with g.degree(i) >= 3 and Yokoi 8-connectivity c8 == 1.

## Side Effects
- None

## Verification
- Run: `cargo test -p vectorcraft-trace`
