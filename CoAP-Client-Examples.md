## Interaction with IKEA Tradfri gateway

The following code shows how to interact with the IKEA Tradfri gateway. Please note that the identity and key must be generated first using the security token on the back of the device (see https://github.com/home-assistant/core/issues/10252).

```csharp
static async Task Main()
{
    using (var coapClient = new CoapFactory().CreateClient())
    {
        Console.WriteLine("< CONNECTING...");

        var connectOptions = new CoapClientConnectOptionsBuilder()
            .WithHost("GW-B8D7AF2B3EA3.fritz.box")
            .WithPort(5684)
            .WithDtlsTransportLayer(new DtlsCoapTransportLayerOptionsBuilder()
                .WithPreSharedKey("IDENTITY", "lqxbBH6o2eAKSo5A")
                .Build())
            .Build();

        await coapClient.ConnectAsync(connectOptions, CancellationToken.None);

        var request = new CoapRequestBuilder()
            .WithMethod(CoapRequestMethod.Get)
            .WithPath("15001")
            .Build();

        var response = await coapClient.RequestAsync(request, CancellationToken.None).ConfigureAwait(false);
        PrintResponse(response);

        request = new CoapRequestBuilder()
            .WithMethod(CoapRequestMethod.Get)
            .WithPath("15001/65550")
            .Build();

        response = await coapClient.RequestAsync(request, CancellationToken.None).ConfigureAwait(false);
        PrintResponse(response);

        request = new CoapRequestBuilder()
            .WithMethod(CoapRequestMethod.Put)
            .WithPath("15001/65550")
            .WithPayload("{\"3311\": [{\"5850\": 1}]}")
            .Build();

        response = await coapClient.RequestAsync(request, CancellationToken.None).ConfigureAwait(false);
        PrintResponse(response);
    }
}

static void PrintResponse(CoapResponse response)
{
    Console.WriteLine("> RESPONSE");
    Console.WriteLine("   + Status         = " + response.StatusCode);
    Console.WriteLine("   + Status code    = " + (int)response.StatusCode);
    Console.WriteLine("   + Content format = " + response.Options.ContentFormat);
    Console.WriteLine("   + Max age        = " + response.Options.MaxAge);
    Console.WriteLine("   + Payload        = " + Encoding.UTF8.GetString(response.Payload.ToArray()));
    Console.WriteLine();
}
```