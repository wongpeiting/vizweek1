<script>
  const width = 600;
  const height = 600;
  const cx = 300;
  const cy = 300;
  const maxRadius = 250;
 // this defines a 600x600 svg canvas, with cx and cy as the center point (300,300) so everything radiates out from here. maxRadius is the maximum distance from the center to the edge, so 250 leaves a 50px margin around the edges.


  const data = [
    { trait: 'Warmth', score: 30 },
    { trait: 'Tension', score: 55 },
    { trait: 'Perfectionism', score: 70 },
    { trait: 'Self-reliance', score: 85 },
    { trait: 'Open-minded', score: 60 },
    { trait: 'Apprehension', score: 5 },
    { trait: 'Privateness', score: 60 },
    { trait: 'Abstractedness', score: 70 },
    { trait: 'Vigilance', score: 55 },
    { trait: 'Sensitivity', score: 30 },
    { trait: 'Social boldness', score: 45 },
    { trait: 'Dutifulness', score: 40 },
    { trait: 'Liveliness', score: 25 },
    { trait: 'Dominance', score: 85 },
    { trait: 'Emotional stability', score: 90 },
    { trait: 'Reasoning', score: 65 },
  ];
 // this is the 16 traits stored as an array of objects. each object has two fields. the order in the array determines where each trait lands on the radar chart.


  const step = (2 * Math.PI) / data.length; // 22.5° in radians
 // a full circle is 2π radians (or 360 degrees). dividing by 16 gives 22.5 degrees.


  // Calculate x, y for each data point
  const points = data.map((d, i) => {
    const angle = i * step;
    const radius = (d.score / 100) * maxRadius;
    const x = cx + radius * Math.cos(angle);
    const y = cy - radius * Math.sin(angle);
    return { ...d, angle, radius, x, y };
  });
 // this loops through every data item and calculates the angle, radius, x/y positions, the last line returns a new object with all original fields (trait, score) plus the computed ones.


  // Build polygon points string
  const polygonPoints = points.map((p) => `${p.x},${p.y}`).join(' ');
 // this takes every point's x/y and joints them into a single string. this is what SVG's <polygon> element needs.


  // Grid circles for reference
  const gridLevels = [20, 40, 60, 80, 100];
 // this determines the width of the concentric cirlces that will visually guide the eye as to what score the person has.


  // Axis lines from center to edge
  const axes = data.map((d, i) => {
    const angle = i * step;
    const x2 = cx + maxRadius * Math.cos(angle);
    const y2 = cy - maxRadius * Math.sin(angle);
    return { ...d, x2, y2, angle };
  });
  // this builds the 16 spoke lines.

</script>


<svg {width} {height}>
  <!-- Grid circles: this loops through [20, 40, 60, 80, 100] and draws a circle for each. -->
  {#each gridLevels as level}
    <circle
      cx={cx}
      cy={cy}
      r={(level / 100) * maxRadius}
      fill="none"
      stroke="#ddd"
      stroke-width="0.3"
    />
  {/each}

  <!-- Axis lines + labels: this loops through the axes and draws lines and labels -->
  {#each axes as axis}
    <line
      x1={cx}
      y1={cy}
      x2={axis.x2}
      y2={axis.y2}
      stroke="#ddd"
      stroke-width="0.5"
    />
    <!-- Label positioned just beyond the outer edge -->
    <text
      x={cx + (maxRadius + 20) * Math.cos(axis.angle)}
      y={cy - (maxRadius + 20) * Math.sin(axis.angle)}
      text-anchor="middle"
      dominant-baseline="central"
      font-size="14"
      fill="#666"
    >
      {axis.trait}
    </text>
  {/each}

  <!-- Filled polygon: this draws the shape connecting all 16 data points. -->
  <polygon
    points={polygonPoints}
    fill="pink"
    fill-opacity="0.3"
    stroke="steelblue"
    stroke-width="0"
  />

  <!-- Data points: this loops through the points and draws a circle for each to indicate the person's scores for each trait. -->
  {#each points as point}
    <circle cx={point.x} cy={point.y} r="4" fill="red" />
  {/each}
</svg>

<style>
  svg {
    display: block;
    margin: 0 auto;
    font-family: 'Inter', sans-serif;
  }

  text {
    font-weight: 500;
    letter-spacing: -0.01em;
  }
</style>
