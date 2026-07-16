interface PaymentProvider

    charge(amount, requestId)

    supportsRefund()

    supportsPartialCapture()

    refund(amount)

    isIdempotent()

# Stripe
class StripeProvider implements PaymentProvider

    charge(amount, requestId)

        print("Charging Stripe")

        return SUCCESS

    refund(amount)

        print("Refund Stripe")

    supportsRefund()

        return true

    supportsPartialCapture()

        return true

    isIdempotent()

        return true

# PayPal
class PaypalProvider implements PaymentProvider

    charge(amount, requestId)

        print("Charging Paypal")

        return SUCCESS

    refund(amount)

        print("Refund Paypal")

    supportsRefund()

        return true

    supportsPartialCapture()

        return false

    isIdempotent()

        return true

# Wallet
class WalletProvider implements PaymentProvider

    charge(amount, requestId)

        if walletBalance < amount

            return FAILED

        deduct amount

        return SUCCESS

    supportsRefund()

        return true

    supportsPartialCapture()

        return false

    isIdempotent()

        return true

# Factory Pattern

class PaymentFactory

    getProvider(type)

        if type == "STRIPE"

            return StripeProvider

        if type == "PAYPAL"

            return PaypalProvider

        if type == "WALLET"

            return WalletProvider
        
# Strategy
interface FraudRule

    check(order)

//Address Check
class AddressRule

    check(order)

        return PASS

//3D Secure Rule
class ThreeDSecureRule

    check(order)

        return PASS

# Fraud Engine

class FraudEngine

    rules

    check(order)

        for every rule

            if rule.check(order) == FAIL

                return FAIL

        return PASS

# EU Rules
rules

AddressRule

↓

CVVRule

↓

ThreeDSecureRule

# Retry Policy 

interface RetryPolicy

    execute(provider, amount)

# If Idempotent Retry
class IdempotentRetry

    execute(provider, amount)

        retry 3 times

            result = provider.charge(amount, requestId)

            if success

                return SUCCESS

        return FAIL    

# If Non-Idempotent Retry
class NonIdempotentRetry

    execute(provider, amount)

        ask provider

        did previous request succeed?

        if unknown

            DO NOT RETRY

        else

            retry once         //this will avoid double charging 


 
# Command Pattern
 interface PaymentCommand

    execute()

    undo()

 //Stripe
 class StripeCommand

    provider

    amount

    execute()

        provider.charge(amount)

    undo()

        if provider.supportsRefund()

            provider.refund(amount)

//Wallet Command
class WalletCommand

    provider

    amount

    execute()

        provider.charge(amount)

    undo()

        provider.refund(amount)

# Checkout Services
class CheckoutService

    FraudEngine

    RetryPolicy

    checkout(order)

        if FraudEngine.check(order)==FAIL

            return FRAUD

        successfulCommands = []

        for every paymentLeg

            provider = PaymentFactory.getProvider(paymentLeg.type)

            command = PaymentCommand(provider)

            result = RetryPolicy.execute(provider)

            if SUCCESS

                successfulCommands.add(command)

            else

                rollback(successfulCommands)

                return FAILED

        return SUCCESS

# Roll back
rollback(successfulCommands)

    for every command in reverse order

        command.undo()



