```turtle folio:document
design:icon-profile%23check-an-icon-against-the-profile a x0k:Design ;
    x0k:status "accepted" ;
    x0k:transcludes design:icon-profile .
```

### Check an icon against the profile

Check an icon's geometry and strokes against the shared drawing rules.

An author, or the composing loop, hands a drawing to the checker and is
told it is accepted or which rule it broke and where — never handed back
a silently altered drawing.

<a name="folio-instance-68747470733a2f2f306b2e636f6d70757465722f6f6e746f6c6f6779236166666f7264616e63652f636865636b5f616e5f69636f6e5f616761696e73745f7468655f70726f66696c65-1"></a><sub data-instance-iri="https://0k.computer/ontology#affordance/check_an_icon_against_the_profile" data-concept-iri="https://0k.computer/ontology#Affordance" data-source-document="corpora/x0k/decisions/design/presentation/icon-profile/check-an-icon-against-the-profile.md"><strong>Affordance</strong> · Check an icon against the profile · <code>https://0k.computer/ontology#affordance/check_an_icon_against_the_profile</code> · <a href="#folio-source-68747470733a2f2f306b2e636f6d70757465722f6f6e746f6c6f6779236166666f7264616e63652f636865636b5f616e5f69636f6e5f616761696e73745f7468655f70726f66696c65-1">source declaration</a></sub><a name="folio-source-68747470733a2f2f306b2e636f6d70757465722f6f6e746f6c6f6779236166666f7264616e63652f636865636b5f616e5f69636f6e5f616761696e73745f7468655f70726f66696c65-1"></a>

```turtle folio:graph
affordance:check_an_icon_against_the_profile a x0k:Affordance ;
    x0k:status "wip" ;
    x0k:claimedFor actor:human,
        actor:ai_agent ;
    x0k:enabledBy software-module:x0k-icon ;
    x0k:requires affordance:declare_an_icon .
```

<picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/actor-dark.svg"><img alt="Actor" src="../../../../assets/icons/actor-light.svg" height="20"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/proven-dark.svg"><img alt="proven" src="../../../../assets/icons/proven-light.svg" height="16"></picture> *proven* · for a person, an agent · reachable through `cli` `x0k-tangle icon`, `sdk` `check`

*realized in* [x0k-icon: the crate](../../../../implementation/icon/crate.md) · [The checker](../../../../implementation/icon/validate.md) · [The faces behind `check`, `affordances`, `declarations` and `icon`](../../../../implementation/tangle/cli-faces.md) · [x0k-tangle: the crate and its CLI](../../../../implementation/tangle/crate.md)

*proven by* each test below, as its chapter tangles it and as it ran at projection.

<details><summary><code>the_tangle_icon_is_accepted</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn the_tangle_icon_is_accepted() {
    let accepted = validate(parse(fixtures::TANGLE).unwrap()).unwrap();
    assert_eq!(accepted.grid(), Grid::Sixteen);
    assert_eq!(accepted.command_count(), 16);
}
```

</details>

<details><summary><code>a_literal_colour_is_refused_by_rule_5</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_literal_colour_is_refused_by_rule_5() {
    let svg = fixtures::TANGLE.replace(r#"stroke="ink" stroke-width="1.5""#, r##"stroke="#111111" stroke-width="1.5""##);
    let defects = validate(parse(&svg).unwrap()).unwrap_err();
    assert_eq!(defects.len(), 1);
    assert_eq!(defects[0].rule, Rule::LiteralPaint);
    assert_eq!(defects[0].element, ElementRef { ordinal: 4, tag: "rect".to_string() });
    assert_eq!(
        defects[0].to_string(),
        "rule 5 (a literal paint): rect #4 — stroke=\"#111111\"; a paint is ink, line, paper, accent or none"
    );
}
```

</details>

<details><summary><code>a_corner_past_the_safe_area_is_refused_by_rule_11</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_corner_past_the_safe_area_is_refused_by_rule_11() {
    let svg = fixtures::TANGLE.replace(r#"x="6.5" y="9.5" width="7""#, r#"x="8.5" y="9.5" width="7""#);
    let defects = validate(parse(&svg).unwrap()).unwrap_err();
    assert_eq!(defects.len(), 1);
    assert_eq!(defects[0].rule, Rule::OutsideTheSafeArea);
    assert_eq!(defects[0].element.ordinal, 4);
    assert!(defects[0].detail.starts_with("far corner at (15.5 13.5)"), "{}", defects[0].detail);
}
```

</details>

<details><summary><code>a_page_over_budget_is_refused_by_rule_12</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_page_over_budget_is_refused_by_rule_12() {
    let svg = fixtures::TANGLE.replace(
        r#"d="M4.5 6.5 H9 M4.5 8.5 H7""#,
        r#"d="M4.5 6.5 H9 M4.5 8.5 H7 M4.5 10.5 H7 M4.5 11 H7 M4.5 12 H7 M4.5 13 H7 M4.5 14 H7""#,
    );
    let defects = validate(parse(&svg).unwrap()).unwrap_err();
    assert_eq!(defects.len(), 1);
    assert_eq!(defects[0].rule, Rule::OverBudget);
    assert_eq!(defects[0].element.ordinal, 0);
    assert_eq!(defects[0].detail, "26 drawing commands; the budget is 24");
}
```

</details>

<details><summary><code>every_broken_rule_is_reported_in_one_pass</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn every_broken_rule_is_reported_in_one_pass() {
    let svg = fixtures::TANGLE
        .replace(r#"stroke="ink" stroke-width="1.5""#, r##"stroke="#111111" stroke-width="1.5""##)
        .replace(r#"x="6.5" y="9.5" width="7""#, r#"x="8.5" y="9.5" width="7""#)
        .replace(
            r#"d="M4.5 6.5 H9 M4.5 8.5 H7""#,
            r#"d="M4.5 6.5 H9 M4.5 8.5 H7 M4.5 10.5 H7 M4.5 11 H7 M4.5 12 H7 M4.5 13 H7 M4.5 14 H7""#,
        );
    assert_eq!(refusals(&svg), vec![Rule::LiteralPaint, Rule::OutsideTheSafeArea, Rule::OverBudget]);
}
```

</details>

<details><summary><code>each_rule_has_a_drawing_that_breaks_only_it</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn each_rule_has_a_drawing_that_breaks_only_it() {
    let cases: Vec<(String, Rule)> = vec![
        (format!("<g viewBox=\"0 0 16 16\">{RING}</g>"), Rule::NotOneRoot),
        (format!("<svg viewBox=\"0 0 16 16\" width=\"16\">{RING}</svg>"), Rule::NotOneRoot),
        (format!("<svg viewBox=\"0 0 16 16\" flair=\"Seal Glow\">{RING}</svg>"), Rule::NotOneRoot),
        (format!("<svg viewBox=\"0 0 20 20\">{RING}</svg>"), Rule::OffGridViewBox),
        (wrap(&format!("{RING}<text x=\"2\" y=\"2\">a</text>")), Rule::UnknownElement),
        (wrap(&format!("{RING}<!-- a comment -->")), Rule::UnknownElement),
        (wrap(&RING.replace("fill=\"none\"", "fill=\"none\" id=\"ring\"")), Rule::UnknownAttribute),
        (wrap(&RING.replace("stroke=\"ink\"", "stroke=\"currentColor\"")), Rule::LiteralPaint),
        (wrap(&RING.replace("stroke=\"ink\"", "stroke=\"paper\"")), Rule::PaperAsStroke),
        (wrap(&RING.replace("stroke-width=\"1.5\"", "stroke-width=\"2\"")), Rule::OffRegisterStroke),
        (wrap(&RING.replace("stroke-width=\"1.5\"", "stroke-width=\"1\" stroke-dasharray=\"2 2\"")), Rule::OffProfileDash),
        (wrap(r#"<path d="M4 4 l8 8" fill="none" stroke="ink" stroke-width="1"/>"#), Rule::RelativeOrUnknownPathCommand),
        (wrap(&RING.replace("r=\"6\"", "r=\"5.25\"")), Rule::OffTheHalfUnit),
        (wrap(&RING.replace("cx=\"8\"", "cx=\"9.5\"")), Rule::OutsideTheSafeArea),
        (wrap(&RING.repeat(9)), Rule::OverBudget),
        (wrap(&format!("<g transform=\"rotate(45)\">{RING}</g>")), Rule::TransformNotATranslation),
        (wrap(&RING.replace("<circle", "<circle transform=\"translate(1 1)\"")), Rule::TransformNotATranslation),
        (wrap(&RING.replace("stroke=\"ink\"", "stroke=\"none\"")), Rule::NothingPainted),
    ];
    for (svg, rule) in cases {
        assert_eq!(refusals(&svg), vec![rule], "{svg}");
    }
}
```

</details>

<details><summary><code>a_flair_name_is_accepted_whatever_theme_it_names</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_flair_name_is_accepted_whatever_theme_it_names() {
    for name in ["seal", "ember-2", "a"] {
        assert_eq!(refusals(&format!("<svg viewBox=\"0 0 16 16\" flair=\"{name}\">{RING}</svg>")), vec![], "{name}");
    }
    for name in ["", "-seal", "seal-", "se--al", "2seal", "url(#x)"] {
        assert_eq!(refusals(&format!("<svg viewBox=\"0 0 16 16\" flair=\"{name}\">{RING}</svg>")), vec![Rule::NotOneRoot], "{name:?}");
    }
}
```

</details>

<details><summary><code>a_translation_moves_the_safe_area_check_with_its_subtree</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_translation_moves_the_safe_area_check_with_its_subtree() {
    let inside = wrap(&format!("<g transform=\"translate(1 1)\">{}</g>", RING.replace("r=\"6\"", "r=\"5\"").replace("cx=\"8\" cy=\"8\"", "cx=\"7\" cy=\"7\"")));
    assert_eq!(refusals(&inside), vec![]);
    let outside = wrap(&format!("<g transform=\"translate(2 2)\">{RING}</g>"));
    assert_eq!(refusals(&outside), vec![Rule::OutsideTheSafeArea, Rule::OutsideTheSafeArea]);
}
```

</details>

<details><summary><code>a_paint_inherited_from_a_group_counts_as_painted</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_paint_inherited_from_a_group_counts_as_painted() {
    let svg = wrap(r#"<g stroke="ink" stroke-width="1.5"><circle cx="8" cy="8" r="6"/></g>"#);
    assert_eq!(refusals(&svg), vec![]);
}
```

</details>

<details><summary><code>a_second_icon_on_one_grid_is_refused_by_rule_15</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_second_icon_on_one_grid_is_refused_by_rule_15() {
    let a = validate(parse(fixtures::TANGLE).unwrap()).unwrap();
    let b = validate(parse(fixtures::WEAVE).unwrap()).unwrap();
    let defects = one_per_grid(&[&a, &b]);
    assert_eq!(defects.len(), 1);
    assert_eq!(defects[0].rule, Rule::TwoIconsOnOneGrid);
    assert_eq!(one_per_grid(&[&a]), vec![]);
}
```

</details>

<details><summary><code>a_figure_admits_its_additions_and_an_icon_refuses_them</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_figure_admits_its_additions_and_an_icon_refuses_them() {
    let figure = r#"<svg viewBox="-50 -30 100 60">
<ellipse cx="0" cy="0" rx="40" ry="14" fill="none" stroke="process" stroke-width="1.7" stroke-opacity="0.8" stroke-dasharray="5 4"/>
<circle cx="-33.4" cy="4.2" r="4.5" fill="paper" stroke="ink" stroke-width="0.8"/>
</svg>"#;
    let accepted = validate_figure(parse(figure).unwrap()).unwrap();
    assert_eq!(accepted.view_box(), [-50.0, -30.0, 100.0, 60.0]);
    let as_icon: Vec<Rule> = match validate(parse(figure).unwrap()) {
        Ok(_) => panic!("an icon has no ellipse, opacity or process paint"),
        Err(defects) => defects.into_iter().map(|d| d.rule).collect(),
    };
    assert!(as_icon.contains(&Rule::OffGridViewBox) && as_icon.contains(&Rule::UnknownElement), "{as_icon:?}");
    let literal = figure.replace(r#"stroke="process""#, r##"stroke="#93abe0""##);
    let rules: Vec<Rule> = validate_figure(parse(&literal).unwrap()).unwrap_err().into_iter().map(|d| d.rule).collect();
    assert_eq!(rules, vec![Rule::LiteralPaint], "a figure paints roles, never colours");
    let faded = figure.replace(r#"stroke-opacity="0.8""#, r#"stroke-opacity="2""#);
    assert!(validate_figure(parse(&faded).unwrap()).is_err(), "an opacity is from 0 to 1");
}
```

</details>

<details><summary><code>a_figure_paints_the_plate_inks_and_strokes_in_screen_pixels</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_figure_paints_the_plate_inks_and_strokes_in_screen_pixels() {
    let figure = r#"<svg viewBox="-10 -10 20 20">
<circle cx="0" cy="0" r="8" fill="slate" stroke="plate" stroke-width="0.8" stroke-dasharray="2.5 2" vector-effect="non-scaling-stroke"/>
<rect x="-2" y="-2" width="4" height="4" fill="live" stroke="ink" stroke-width="0.8" vector-effect="non-scaling-stroke"/>
</svg>"#;
    let accepted = validate_figure(parse(figure).unwrap()).expect("the inks and the screen-pixel unit are a figure's");
    let ring = &accepted.elements()[0];
    assert_eq!((&ring.fill, &ring.stroke, ring.non_scaling_stroke), (&Some(Paint::Colour("slate")), &Some(Paint::Colour("plate")), true));
    let as_icon: Vec<Rule> = validate(parse(figure).unwrap()).unwrap_err().into_iter().map(|d| d.rule).collect();
    assert!(as_icon.contains(&Rule::LiteralPaint) && as_icon.contains(&Rule::UnknownAttribute), "an icon paints four roles at its grid's widths: {as_icon:?}");
    for refused in [
        figure.replace("non-scaling-stroke\"/>\n  <rect", "none\"/>\n  <rect"),
        r#"<svg viewBox="-10 -10 20 20"><g stroke="ink" vector-effect="non-scaling-stroke"><circle cx="0" cy="0" r="8"/></g></svg>"#.to_owned(),
    ] {
        let rules: Vec<Rule> = validate_figure(parse(&refused).unwrap()).unwrap_err().into_iter().map(|d| d.rule).collect();
        assert_eq!(rules, vec![Rule::UnknownAttribute], "the unit is `non-scaling-stroke` on a drawn element: {refused}");
    }
}
```

</details>

<details><summary><code>a_figure_paints_the_colour_of_the_words_it_stands_among</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_figure_paints_the_colour_of_the_words_it_stands_among() {
    let figure = r#"<svg viewBox="-1 -1 2 2"><path d="M0 -0.5 L0.5 0.5 L-0.5 0.5 Z" fill="currentColor" stroke="currentColor" stroke-width="0.06"/></svg>"#;
    let accepted = validate_figure(parse(figure).unwrap()).expect("currentColor is a figure's paint");
    let star = &accepted.elements()[0];
    assert_eq!((&star.fill, &star.stroke), (&Some(Paint::Colour(CURRENT_COLOUR)), &Some(Paint::Colour(CURRENT_COLOUR))));
    let as_icon: Vec<Rule> = validate(parse(figure).unwrap()).unwrap_err().into_iter().map(|d| d.rule).collect();
    assert!(as_icon.contains(&Rule::LiteralPaint), "an icon paints its four roles: {as_icon:?}");
}
```

</details>

<details><summary><code>a_figures_group_applies_one_drawing_primitive_and_an_icon_none</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_figures_group_applies_one_drawing_primitive_and_an_icon_none() {
    let figure = r#"<svg viewBox="-10 -10 20 20"><g repeat="36" step="rotate(10)" stroke="plate" stroke-width="0.8" vector-effect="non-scaling-stroke"><line x1="0" y1="-8" x2="0" y2="-9"/></g></svg>"#;
    let accepted = validate_figure(parse(figure).unwrap()).expect("a group applies a primitive at the figure grade");
    assert_eq!(accepted.elements()[0].primitive, [("repeat".to_owned(), "36".to_owned()), ("step".to_owned(), "rotate(10)".to_owned())]);
    let as_icon: Vec<Defect> = validate(parse(figure).unwrap()).unwrap_err();
    assert!(as_icon.iter().any(|d| d.rule == Rule::UnknownAttribute && d.detail.contains("`repeat`")), "an icon applies no primitive");
    for refused in [
        figure.replace(r#"repeat="36" "#, ""),
        figure.replace(r#"repeat="36""#, r#"repeat="36" sector="4 8 0 90""#),
    ] {
        let rules: Vec<Rule> = validate_figure(parse(&refused).unwrap()).unwrap_err().into_iter().map(|d| d.rule).collect();
        assert!(!rules.is_empty() && rules.iter().all(|r| *r == Rule::UnknownAttribute), "a setting needs its one primitive: {refused}");
    }
}
```

</details>

<details><summary><code>a_sector_dashes_its_outline_and_no_other_group_takes_a_dash</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_sector_dashes_its_outline_and_no_other_group_takes_a_dash() {
    let figure = r#"<svg viewBox="-10 -10 20 20"><g sector="4 8 0 90" stroke="plate" stroke-width="0.8" stroke-dasharray="2.5 2" vector-effect="non-scaling-stroke"/></svg>"#;
    let accepted = validate_figure(parse(figure).unwrap()).expect("a group drawing a sector dashes the outline it draws");
    assert_eq!(accepted.elements()[0].dasharray, Some(vec![2.5, 2.0]));
    let drawn = r#"<line x1="0" y1="-8" x2="0" y2="-9"/></g></svg>"#;
    for refused in [
        figure.replace(r#"sector="4 8 0 90""#, r#"repeat="4""#).replace("/></svg>", &format!(">{drawn}")),
        figure.replace(r#"sector="4 8 0 90" "#, "").replace("/></svg>", &format!(">{drawn}")),
    ] {
        let rules: Vec<Rule> = validate_figure(parse(&refused).unwrap()).unwrap_err().into_iter().map(|d| d.rule).collect();
        assert!(rules.contains(&Rule::UnknownAttribute) && rules.iter().all(|r| *r == Rule::UnknownAttribute), "only a sector draws an outline of its own to dash: {refused}");
    }
}
```

</details>

<details><summary><code>a_figures_polyline_takes_its_points_from_an_input_and_an_icons_none</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/icon/validate.md#chunk-tests">#tests</a> in The checker</summary>

```rust
#[test]
fn a_figures_polyline_takes_its_points_from_an_input_and_an_icons_none() {
    let figure = r#"<svg viewBox="-1 -1 2 2"><polyline points="{sigil}" stroke="ink" stroke-width="1.04" vector-effect="non-scaling-stroke"/></svg>"#;
    let accepted = validate_figure(parse(figure).unwrap()).expect("a figure's polyline reads its points from an input");
    assert_eq!(accepted.elements()[0].primitive, [("points".to_owned(), "{sigil}".to_owned())]);
    let icon = figure.replace(r#"viewBox="-1 -1 2 2""#, r#"viewBox="0 0 16 16""#).replace(r#" vector-effect="non-scaling-stroke""#, "");
    let as_icon: Vec<Defect> = validate(parse(&icon).unwrap()).unwrap_err();
    assert!(as_icon.iter().any(|d| d.rule == Rule::UnknownAttribute && d.detail.contains("`points`")), "an icon reads no input");
    for refused in [r#"points="0,0 {sigil}""#, r#"points="{sigil} {tick}""#] {
        assert!(parse(&figure.replace(r#"points="{sigil}""#, refused)).is_err(), "an input stands for the whole of `points`: {refused}");
    }
    assert!(parse(r#"<svg viewBox="-1 -1 2 2"><line x1="{a}" y1="0" x2="1" y2="1" stroke="ink"/></svg>"#).is_err(), "a line's ends are numbers");
}
```

</details>

<details><summary><code>icon_accepts_a_declaration_in_the_profile</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/tangle/cli-faces.md#chunk-tests-icon">#tests-icon</a> in The faces behind `check`, `affordances`, `declarations` and `icon`</summary>

```rust
#[test]
fn icon_accepts_a_declaration_in_the_profile() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc_with_icon(PERSON));

    let out = run(&["icon"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "the design's own mark was refused: {stderr}");
    assert!(stderr.contains("1 icon(s) checked, 0 refused"), "{stderr}");
}
```

</details>

<details><summary><code>icon_refuses_a_drawing_by_rule_naming_the_element_and_fails</code> · <picture><source media="(prefers-color-scheme: dark)" srcset="../../../../assets/icons/passed-dark.svg"><img alt="passed" src="../../../../assets/icons/passed-light.svg" height="16"></picture> passed · <a href="../../../../implementation/tangle/cli-faces.md#chunk-tests-icon">#tests-icon</a> in The faces behind `check`, `affordances`, `declarations` and `icon`</summary>

```rust
#[test]
fn icon_refuses_a_drawing_by_rule_naming_the_element_and_fails() {
    let tmp = TempDir::new().unwrap();
    let literal = PERSON.replacen("stroke=\"ink\"", "stroke=\"#111111\"", 1);
    write(tmp.path(), "docs/fixture.md", &design_doc_with_icon(&literal));

    let out = run(&["icon"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(!out.status.success(), "a literal paint passed: {stderr}");
    assert!(stderr.contains("rule 5 (a literal paint): circle #1"), "the rule and the element: {stderr}");
    assert!(stderr.contains("fixture.md § Frob the widget"), "and where: {stderr}");
    assert!(stderr.contains("1 icon(s) checked, 1 refused"), "{stderr}");
}
```

</details>


Its mark is a drawing checked against its frame.

```svg x0k:icon
<svg viewBox="0 0 16 16">
  <rect x="1.5" y="1.5" width="10" height="10" rx="1" fill="none" stroke="line" stroke-width="1"/>
  <path d="M6.5 3.5 L9 6.5 L6.5 9 L4 6.5 Z" fill="none" stroke="ink" stroke-width="1.5"/>
  <path d="M8.5 12 L10.5 14 L14.5 9.5" fill="none" stroke="ink" stroke-width="1.5"/>
</svg>
```
