vices@debian-asusT:~/beefchain-refactor-test/starknet$ echo ""
echo "=== 📊 VERIFICANDO CONTRATOS COMPILADOS ==="
find target -name "*.contract_class.json" -exec basename {} .contract_class.json \; | sort -u

echo ""
echo "=== 🎯 DECLARANDO CONTRATO ANIMAL ==="
sncast declare \
  --contract-name Animal \
  --package beefchain \
  --url https://ztarknet-madara.d.karnot.xyz

=== 📊 VERIFICANDO CONTRATOS COMPILADOS ===
beefchain_Animal
beefchain_integrator
beefchain_price_verification_verifier
beefchain_private_transfer_verifier
beefchain_zec_sale_verifier

=== 🎯 DECLARANDO CONTRATO ANIMAL ===
[WARNING] RPC node with the url https://ztarknet-madara.d.karnot.xyz uses incompatible version 0.9.0. Expected version: 0.10.0
   Compiling beefchain v1.0.0 (/home/vices/beefchain-refactor-test/starknet/Scarb.toml)
warn: Unused import: `beefchain::types::telemetry::ContractAddress`
 --> /home/vices/beefchain-refactor-test/starknet/src/types/telemetry.cairo:5:15
use starknet::ContractAddress;
              ^^^^^^^^^^^^^^^

warn: Unused import: `beefchain::types::zk_proofs::ContractAddress`
 --> /home/vices/beefchain-refactor-test/starknet/src/types/zk_proofs.cairo:5:15
use starknet::ContractAddress;
              ^^^^^^^^^^^^^^^

warn[E0001]: Unused variable. Consider ignoring by prefixing with `_`.
 --> /home/vices/beefchain-refactor-test/starknet/src/animal.cairo:909:17
            let from_zk = if public_inputs.len() > 0 {
                ^^^^^^^

    Finished `release` profile target(s) in 53 seconds
Success: Declaration completed

Class Hash:       0x77b6b2a031fdb2247423dda87eea78cc0a002653c57b442c0b26e232e99f4bf
Transaction Hash: 0x341ea17ded2bd0dac9709d1fe48d0eb89e8fba0ddb18c0195ae80b28a18824d

To see declaration details, visit:
class: https://sepolia.starkscan.co/class/0x077b6b2a031fdb2247423dda87eea78cc0a002653c57b442c0b26e232e99f4bf
transaction: https://sepolia.starkscan.co/tx/0x0341ea17ded2bd0dac9709d1fe48d0eb89e8fba0ddb18c0195ae80b28a18824d

To deploy a contract of this class, run:
sncast --account ztarknet deploy --class-hash 0x77b6b2a031fdb2247423dda87eea78cc0a002653c57b442c0b26e232e99f4bf --url https://ztarknet-madara.d.karnot.xyz




vices@debian-asusT:~/beefchain-refactor-test/starknet$ sncast --account ztarknet deploy --class-hash 0x77b6b2a031fdb2247423dda87eea78cc0a002653c57b442c0b26e232e99f4bf --url https://ztarknet-madara.d.karnot.xyz
[WARNING] RPC node with the url https://ztarknet-madara.d.karnot.xyz uses incompatible version 0.9.0. Expected version: 0.10.0
Success: Deployment completed

Contract Address: 0x0661fb12bf66273a38971888724b1801fcf605b339e065fc8838952207dad01c
Transaction Hash: 0x04279692177a3613b49d88266e3ace2e930d26f813e04f134892d6c43ed80c2a

To see deployment details, visit:
contract: https://sepolia.starkscan.co/contract/0x0661fb12bf66273a38971888724b1801fcf605b339e065fc8838952207dad01c
transaction: https://sepolia.starkscan.co/tx/0x04279692177a3613b49d88266e3ace2e930d26f813e04f134892d6c43ed80c2a

vices@debian-asusT:~/beefchain-refactor-test/starknet$ 
