## Contents
1. [Including Riko in your project](https://github.com/rishabh9/riko/wiki/Including-Riko-in-your-project)
2. [Implement UpstoxAuthService](https://github.com/rishabh9/riko/wiki/Implement-UpstoxAuthService)
3. [Creating beans](https://github.com/rishabh9/riko/wiki/Creating-beans)
4. [Log into Upstox](https://github.com/rishabh9/riko/wiki/Log-into-Upstox)
5. [Connect to Upstox WebSocket](https://github.com/rishabh9/riko/wiki/Connecting-to-WebSocket)

There's a demo project `riko-starter`, available for your reference [here](https://github.com/rishabh9/riko-starter), demonstrating the usage of Riko. Feel free to use it as a starter for your own project.

<sub>
  <h4>ATTENTION</h4>
  <p>The following assumption is made for the examples:
    <ol>
      <li>You have an account with <a href="https://upstox.com/">Upstox</a>.</li>
      <li>You have created an <em>app</em> under <a href="https://developer.upstox.com/">Upstox's Developer Account</a>.</li>
      <li>For the same <em>app</em> discussed above, you have subscribed to both:
        <ol>
        <li>Interactive API (Access to Orders, Positions, Holdings, limits)</li>
        <li>Historical API (Access to OHLC data)</li>
      </li>
      <li>You have access to your <em>app's</em> <b>API Key</b> and <b>API Secret</b>.
      <li>All examples use the code samples from the demo project <code>riko-starter</code>.</li>
    </ol>
  </p>
</sub>