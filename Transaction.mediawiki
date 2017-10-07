try {
        // do your database transaction here
    } catch (\Illuminate\Database\QueryException $e) {
        // something went wrong with the transaction, rollback
    } catch (\Exception $e) {
        // something went wrong elsewhere, handle gracefully
    }