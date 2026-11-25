# Timing for TROVIS-VIEW and polling clients

**English** | [Deutsch](https://github.com/macsobeck/trovis-proxy/wiki/Timing-f%C3%BCr-TROVIS-VIEW-und-Polling-Clients)

## When you use TROVIS-VIEW

Choose **Multi-client incl. TROVIS-VIEW**. A configuration readout consists of a series of related requests. TROVIS-VIEW can pause between those requests while the readout is still in progress. The **0.80 s** sequence window gives TROVIS-VIEW time to send its next request before the proxy lets another client take over. It also helps defer scheduled TCP reconnects until the sequence finishes.

Use this preset when **Node-RED or Home Assistant keeps polling in the background** during a TROVIS-VIEW readout. Expect some background polls to take longer while the readout is in progress.

## When you only use polling clients

Choose **Multi-client without TROVIS-VIEW**. A typical Node-RED or Home Assistant setup reads values such as the flow temperature or pump status at regular intervals. These reads can usually take turns with requests from other clients. The **0.20 s** sequence window gives a waiting client an earlier turn. This is also the starting point for a single polling client.

## When to use Custom

If you normally run polling clients and only use TROVIS-VIEW for maintenance, you can select the TROVIS-VIEW preset before a readout and switch back afterward. Use **Custom** if you observe that your setup needs a different window.

To check the setting, run two consecutive TROVIS-VIEW readouts while background polling continues. Watch whether both readouts complete and whether the polling clients report timeouts. The presets change how clients take turns. Controller response timeouts and the minimum interval between requests are configured separately under **Advanced communication settings**.

