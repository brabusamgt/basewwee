# basewweeimport time
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

# USDC on Base (official)
USDC = Web3.to_checksum_address("0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913")

# keccak256("Transfer(address,address,uint256)")
TRANSFER_TOPIC = "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef"

USDC_DECIMALS = 6


def parse_addr(topic_bytes):
    return Web3.to_checksum_address("0x" + topic_bytes.hex()[-40:])


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))
    if not w3.is_connected():
        raise RuntimeError("❌ Cannot connect to Base RPC")

    print("✅ Connected to Base")
    last = w3.eth.block_number
    print("Starting block:", last)

    while True:
        try:
            current = w3.eth.block_number

            if current > last:
                for b in range(last + 1, current + 1):
                    logs = w3.eth.get_logs(
                        {
                            "fromBlock": b,
                            "toBlock": b,
                            "address": USDC,
                            "topics": [TRANSFER_TOPIC],
                        }
                    )

                    if logs:
                        print(f"\nBlock {b} | USDC transfers: {len(logs)}")

                    for log in logs[:100]:
                        from_addr = parse_addr(log["topics"][1])
                        to_addr = parse_addr(log["topics"][2])
                        amount_raw = int.from_bytes(log["data"], "big")
                        amount_usdc = amount_raw / (10 ** USDC_DECIMALS)

                        print(
                            f"USDC {amount_usdc} | {from_addr} -> {to_addr} | tx={log['transactionHash'].hex()}"
                        )

                last = current

            time.sleep(2)

        except KeyboardInterrupt:
            print("\nStopped.")
            return

        except Exception as e:
            print("Error:", str(e))
            time.sleep(3)


if __name__ == "__main__":
    main()
